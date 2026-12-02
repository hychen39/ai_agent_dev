
# Multiple Schemas 

## 使用 Multiple Schemas 的原因

在 LangGraph 中，使用多個狀態架構（Multiple State Schemas）的主要原因，是為了在複雜的 AI 工作流中實現資訊隔離、權限控制與結構簡化。

預設情況下，LangGraph 的所有節點（Nodes）都共享同一個全域狀態（State）。但當應用程式變得龐大時，讓所有節點都能讀寫每一筆資料，會導致狀態變得臃腫且難以維護。透過多個狀態架構，你可以定義特定節點只能看到或修改特定的資料欄位。


以下是幾種常見需要用到 Multiple State Schemas 的實際情境：1

1. 父子圖結構 (Parent-Child Graphs)在大型系統中，通常會有一個主要的「調度員圖」（Parent Graph）和多個負責特定任務的「專家子圖」（Child Graphs）。
   - 全域狀態 (Parent State)：記錄整體對話歷史、使用者 ID、當前任務狀態。
   - 子圖狀態 (Child State)：例如一個負責「資料庫查詢」的子圖，它的狀態只需要包含 sql_query 和 raw_results。子圖執行完後，只把最終提煉出的 summary 回傳給父圖，其餘的中間流程資料全部丟棄，保持主圖乾淨。

2. 輸入/輸出 閘門過濾 (Input/Output Gatekeeping)有時候你希望圖表接收的資料格式、內部運作的格式與最終輸出的格式完全不同。
    - Input Schema：只允許接收使用者的 question（字串）。
    - Internal State Schema：圖表內部運作時，需要額外記錄 chat_history、retrieved_documents、reflection_logs 等複雜欄位。
    - Output Schema：最終結束時，只過濾並輸出 final_answer（字串）給前端，隱藏所有中間的思考與檢索過程。

3. 隊長與隊員模式 (Supervisor / Multi-Agent Systems)
在多 Agent 架構中，有一個監督者（Supervisor）和多個代理人（Agents，如：研究員、程式設計師、寫作者）。
- 監督者狀態：需要看見全局，包含任務清單、下一棒是誰、目前的整體進度。
- 研究員狀態：只需要知道 search_keywords 和 scraped_content。它不需要知道程式設計師那邊的 Bug 報告。使用獨立的 Schema 可以防止研究員 Agent 被其他無關的 Agent 資訊干擾。

> 簡單應用原則:
> 當需要隔離不同角色、不同任務或不同資料流的資訊時，就可以考慮使用 Multiple State Schemas。

## 私有狀態 (Private State) 與 公有狀態 (Public State)

私有狀態的主要目的是資料隔離及減少資料量。

例如, 工作流中包含了 5 個不同的 Agent 輪流協作，整個流程下來歷史紀錄(Short-term Memory)非常龐大。
- 如果把所有資料都放在公有狀態，每個 Agent 每次執行都會讀取到全部的無關上下文，導致 LLM 的 Token 消耗量暴增，甚至超出脈絡長度（Context Window）。
- 使用私有狀態可以讓特定 Agent 擁有自己的局部變數（例如：程式碼執行節點只需要 raw_code 與 error_log），不與其他 Agent 的狀態混淆。

特性 | 公有狀態 (Public State / I/O Schema) | 私有狀態 (Private State / State Schema)
--|--|--
可見度 | 外部使用者、API 呼叫者、父圖看得到 | 只有圖內部的節點（Nodes）看得到
主要功能 | 定義輸入輸出標準、簡化對外介面 | 記錄中間流程、暫存變數、資料安全過濾
資料生命週期 | 伴隨整個 Graph 的生命週期開始與結束 | 通常隨內部運作結束而釋放或被過濾
典型範例 | user_question, final_reply | vector_db_results, internal_logs, is_retry

## 節點間傳遞私有狀態 (Passing Private State Between Nodes)

Overall State 進 Node 1.
Node 2 與 Node 3 是交換私有狀態的節點。
Node 3 會回傳 Overall State 給 Node 4。

```mermaid
flowchart TD
    START([START])
    N1[node_1]
    N2[node_2]
    N3[node_3]
    END([END])

    START -->|"OverallState"| N1
    N1 -->|"OverallState"| N2
    subgraph "Local State Flow"
        N2 -->|"LocalState"| N3
    end
    N3 -->|"OverallState"| N4
    N4 -->|"OverallState"| END
```

Node 1 則輸入與輸出都是 Overall State

Node 2 需要做 State 的轉換，從 Overall State 轉換成 Local State。

Node 3 也要做 State 的轉換，輸入 Local State，輸出則是 Overall State，回傳給 Node 4。

所以 Node 1 ～ 4 的 function signature 可能會長這樣：

```python
def node_1(overall_state: OverallState) -> OverallState:
    # 轉換 OverallState 成 LocalState
    ...
    return local_state

def node_2(local_state: OverallState) -> LocalState:
    # 處理 LocalState
    ...
    return local_state

def node_3(local_state: LocalState) -> OverallState:
    # 處理 LocalState 並回傳 OverallState
    ...
    return overall_state

def node_4(overall_state: OverallState) -> OverallState:
    # 處理 OverallState
    ...
    return overall_state
```

簡單規納:
> 當需要在不同節點間傳遞私有狀態時，通常會有一個節點負責將 Overall State 轉換成 Local State，然後其他節點只處理 Local State，最後再將 Local State 回傳成 Overall State。


## Overall State 與 Local State 間的關係

前一節用四個節點說明私有資料的傳遞。本節進一步回答：建立圖時只傳入 `OverallState`，LangGraph 如何知道並維護 `LocalState`？

**`OverallState` 定義圖的主要狀態欄位；節點使用的 `LocalState` 可以再加入其他欄位，因此不必是 `OverallState` 的子集。** 

LangGraph 會以已註冊的欄位維護圖的狀態。每個欄位對應一個 state channel，負責保存該欄位的值並接收更新。

前一節所說的「轉換」，可具體理解為：節點讀取指定欄位，計算後回傳其他欄位的更新。

節點回傳的字典會更新圖中對應的欄位，其餘欄位保持原值。下一個節點再依自己的輸入 Schema，讀取所需的欄位。

### 最小範例：兩個節點交換私有資料

沿用 `node_1 → node_2 → node_3 → node_4` 的流程。`OverallState` 的 `text` 保存主要文字；`LocalState` 的 `local_data` 保存中間結果，由 `node_2` 寫入、`node_3` 讀取。

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END


class OverallState(TypedDict):
    text: str


class LocalState(TypedDict):
    local_data: str
    exec_timestamp: Annotated[list[str], operator.add]  # 這個欄位會累加每次執行的時間戳


def node_1(state: OverallState) -> OverallState:
    return {"text": state["text"].strip()}


def node_2(state: OverallState) -> LocalState:
    timestamp_str = datetime.now().isoformat()
    return {"local_data": state["text"].upper(), "exec_timestamp": [timestamp_str]}


def node_3(state: LocalState) -> OverallState:
    return {"text": f"處理結果：{state['local_data']}"}


def node_4(state: OverallState) -> OverallState:
    return {"text": state["text"] + "。"}


builder = StateGraph(OverallState)
builder.add_node("node_1", node_1)
builder.add_node("node_2", node_2)
builder.add_node("node_3", node_3)  # 從輸入型別 LocalState 註冊 local_data
# builder.add_node("node_3", node_3, input_schema=LocalState)  # 也可明確指定輸入型別
builder.add_node("node_4", node_4)
builder.add_edge(START, "node_1")
builder.add_edge("node_1", "node_2")
builder.add_edge("node_2", "node_3")
builder.add_edge("node_3", "node_4")
builder.add_edge("node_4", END)

graph = builder.compile()
print(graph.invoke({"text": " hello "}))
```

預期輸出：

```text
{'text': '處理結果：HELLO。'}
```

### LangGraph 如何維護這些欄位？

1. **建圖時註冊欄位。** 
   - `StateGraph(OverallState)` 先註冊 `text`。加入 `node_3` 時，LangGraph 從第一個參數的型別註記推斷輸入 Schema 為 `LocalState`，再註冊 `local_data`。
   - 這些設定在執行前就已建立。
   - 也可用 `builder.add_node("node_3", node_3, input_schema=LocalState)` 明確指定輸入 Schema，取代範例中對應的呼叫。
  
2. **執行時依輸入 Schema 取值。** 
   - `node_2` 接收 `OverallState` 的 `text`；`node_3` 接收 `LocalState` 的 `local_data`。
   - 這稱為資料投影（Data Projection），也就是從圖的狀態中取出節點需要的欄位。
  
3. **將回傳字典套用為局部更新。** 
   - `node_2` 回傳的 `local_data` 寫入已註冊的 channel。
   - 每個欄位依自己的 Reducer 規則更新；本例未指定自訂 Reducer，因此更新會覆蓋該欄位的舊值，未回傳的欄位則保留。


### 本節參考資料：

- [Graph API：Multiple schemas 與 Reducers](https://docs.langchain.com/oss/python/langgraph/graph-api#multiple-schemas)
- [Use the graph API：Pass private state between nodes](https://docs.langchain.com/oss/python/langgraph/use-graph-api#pass-private-state-between-nodes)
- [StateGraph 原始碼：add_node 的輸入 Schema 推斷與註冊](https://github.com/langchain-ai/langgraph/blob/main/libs/langgraph/langgraph/graph/state.py)


## Input/Output Schema 

### Input/Output Schema 的目的

Input/Output Schema（輸入/輸出架構） 的目的，是為了解耦「外部溝通介面」與「內部工作狀態」。

Input Schema 定義了圖表對外接收的資料格式, 可以視為 Graph 的「輸入介面」。

Input Schema 隱藏了 Graph 內部的複雜 State, 使用者只需要知道提供那些欄位即可。

Output Schema 定義了圖表對外輸出的資料格式, 可以視為 Graph 的「輸出介面」。

因為解耦「外部溝通介面」與「內部工作狀態」，所以即使 Graph 內部的 State 結構改變了，只要 Output Schema 不變，外部使用者就不需要修改程式碼。


```mermaid
flowchart TD
    START([START])
    N1[node_1]
    N2[node_2]
    N3[node_3]
    N4[node_4]
    END([END])

    START -->|"Input Schema"| N1
    subgraph "Local State Flow"
        N1 -->|"LocalState"| N2
        N2 -->|"LocalState"| N3
    end
    N3 -->|"OverallState"| N4
    N4 -->|"Output Schema"| END
```

### 指定 Graph 的 Input/Output Schema

在建立 Graph 時，可以指定 Input/Output Schema:

```python
builder = StateGraph(OverallState, input_schema=InputSchema, output_schema=OutputSchema)
```

## 使用 Pydantic Model 定義 Input/Output Schema 

LangGraph API 只會在 Input Node（圖的入口）自動執行 Pydantic 的 __init__ 驗證。
- 參考 [Use pydantic models for graph state | Use the graph API - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/use-graph-api#use-pydantic-models-for-graph-state)

在最後一個 Node 時，可要使用 `llm.with_structured_output(output_schema)` 強制 LLM 的輸出符合 Output Schema。

所以，可在 Input 及 Output Node 使用 Pydantic Model 定義 Input/Output Schema，確保資料格式正確。

另外，在內部節點中，使用 Pydantic Model 會增加執行期效能開銷（Performance Overhead）。
- 因為 LangGraph 會在每個節點呼叫時, 呼叫 `model_dump()` 將 Pydantic Model 轉換成 dict 
- LangGraph API 內部運作使用 `TypedDict`，所以在內部節點使用 Pydantic Model 會增加不必要的轉換成本。

圖中標示 TypedDict 與 Pydantic Model schema 的可使用的位置：

```mermaid
flowchart TD
    START([START])
    N1[node_1]
    N2[node_2]
    N3[node_3]
    N4[node_4]
    END([END])

    START -->|"Input Schema(TypedDict or Pydantic Model)"| N1
    subgraph "Local State Flow"
        N1 -->|"LocalState(TypedDict)"| N2
        N2 -->|"LocalState(TypedDict)"| N3
    end
    N3 -->|"OverallState(TypedDict)"| N4
    N4 -->|"Output Schema (TypedDict or Pydantic Model)"| END
```

範例
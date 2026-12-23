
# Multiple Schemas 

## 使用 Multiple Schemas 的原因

在 LangGraph 中，使用多個狀態架構（Multiple State Schemas）的主要原因，是為了在複雜的 AI 工作流中實現**資訊隔離**、**權限控制**與**結構簡化**。

預設情況下，LangGraph 的所有節點（Nodes）都共享同一個全域狀態（State）。

但當應用程式變得龐大時，讓所有節點都能讀寫每一筆資料，會導致狀態龐大而難以維護。

透過多個狀態架構(multiple state schemas)，可以定義特定節點只能看到或修改特定的資料欄位。

### 應用情境

以下是幾種常見需要用到 Multiple State Schemas 的實際情境：

1. 父子圖結構 (Parent-Child Graphs)在大型系統中，通常會有一個主要的「調度員圖」（Parent/Master Graph）和多個負責特定任務的「專家子圖」（Child Graphs）。
   - 全域狀態 (Parent State)：記錄整體對話歷史、使用者 ID、當前任務狀態。
   - 子圖狀態 (Child State)：例如一個負責「資料庫查詢」的子圖，它的狀態只需要包含 sql_query 和 raw_results。子圖執行完後，只把最終提煉出的 summary 回傳給父圖，其餘的中間流程資料全部丟棄，保持全域狀態乾淨。

2. 輸入/輸出 閘門過濾 (Input/Output Gate-keeping)有時候你希望 Graph 接收的資料格式、內部運作的格式與最終輸出的格式完全不同。
    - Input Schema (輸入結構)：只允許接收使用者的 question（字串）。
    - Internal State Schema (內部狀態結構)：Graph 內部運作時，需要額外記錄 chat_history、retrieved_documents、reflection_logs 等複雜欄位。
    - Output Schema (輸出結構)：最終結束時，只過濾並輸出 final_answer（字串）給前端，隱藏所有中間的思考與檢索過程。

3. 隊長與隊員模式 (Supervisor / Multi-Agent Systems)
  在多 Agent 架構中，有一個監督者（Supervisor）和多個代理人（Agents，如：研究員、程式設計師、寫作者）。

     - 監督者狀態：需要看見全局，包含任務清單、下一棒是誰、目前的整體進度。
     - 研究員狀態：只需要知道 search_keywords 和 scraped_content。它不需要知道程式設計師那邊的 Bug 報告。使用獨立的 Schema 可以防止研究員 Agent 被其他無關的 Agent 資訊干擾。

> 簡單應用原則:
> 當需要隔離不同角色、不同任務或不同資料流的資訊時，就可以考慮使用 Multiple State Schemas。

![使用 Multiple State Schemas 的三種情境。父子圖交換 sql_query 與 summary，前端傳入 question 並收到 final_answer，多 Agent 依角色使用各自需要的欄位。](img/multiple-state-schemas-card.png)

## 私有狀態 (Private State) 與 公有狀態 (Public State)

公有狀態 (Public State / I/O Schema) 是 Graph 對外的輸入/輸出介面，通常會被使用者、API 呼叫者或父圖看到。

私有狀態 (Private State / State Schema) 是 Graph 內部的工作狀態，通常只會被圖內部的節點看到。

**私有狀態的主要目的是資料隔離及減少整體系統的資料量。**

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

若使用多個狀態結構，某些結點就必須負責去更新私有狀態的欄位，或將私有狀態的欄位更新回公有狀態的欄位。

這些節點通常位於圖的入口或出口，負責接收公有狀態（Overall State），更新私有狀態（Local State），或接收私有狀態，更新公有狀態。

例如下圖中，Node 1 與 Node 4 都使用 Overall State，而 Node 2 與 Node 3 則使用 Local State。
- Node 2 subgraph 的進入結點，將 Overall State 轉換成 Local State。
- Node 3 subgraph 的出口結點，將 Local State 回傳成 Overall State。

```mermaid
flowchart TD
    START([START])
    N1[node_1]
    N2[node_2]
    N3[node_3]
    N4[node_4]
    END([END])

    START -->|"OverallState"| N1
    N1 -->|"OverallState"| N2
    subgraph " "
        N2 -->|"LocalState"| N3
    end
    N3 -->|"OverallState"| N4
    N4 -->|"OverallState"| END
```

所以 Node 1 ～ 4 的 function signature 可能會長這樣：

```python
def node_1(overall_state: OverallState) -> dict:
    # 接收 OverallState 的欄位，並做計算    
    ...
    # 回傳要更新的 OverallState 欄位
    return {"overall_state_field_1": value_1, "overall_state_field_2": value_2, ...}

def node_2(overall_state: OverallState) -> dict:
    # 接收 OverallState 的欄位，並做計算
    ...
    # 更新的 LocalState 欄位
    return {"local_state_field_1": value_1, "local_state_field_2": value_2, ...}

def node_3(local_state: LocalState) -> dict:
    # 接收 LocalState 的欄位，並做計算
    ...
    # 回傳要更新的 OverallState 欄位
    return {"overall_state_field_1": value_1, "overall_state_field_2": value_2, ...}

def node_4(overall_state: OverallState) -> dict:
    # 接收 OverallState
    ...
    # 回傳要更新的 OverallState 欄位
    return {"overall_state_field_1": value_1, "overall_state_field_2": value_2, ...}
```

簡單規納:
> 當需要在不同節點使用不同的狀態結構時，通常會有一個節點負責接收 Overall State，並用來更新 Local State。一定會有另一個節點負責接收 Local State，並用來更新 Overall State。
> 這樣就能在節點間傳遞私有狀態，並保持圖的整體狀態乾淨。


## Overall State 與 Local State 間的關係

### LangGraph 如何知道並維護 Local State？

前一節用四個節點說明私有資料的傳遞。

本節進一步回答：建立圖時只傳入 `OverallState`，LangGraph 如何知道並維護 `LocalState`？

**`OverallState` 定義圖的主要狀態欄位。`LocalState` 作為節點的輸入 schema。

節點的輸入的 Schema 可以新增其它的欄位。

LangGraph 會為圖的 state schema 及節點的輸入 schema 建立對應的狀態通道（State Channel），用來維護這些欄位的值。
  - 每個欄位對應一個 **state channel**，負責保存該欄位的值並接收更新。

LangGraph 會透過狀態通道來更新欄位的值：
- 一般欄位預設以新值取代舊值。
- 若欄位設定了 reducer，LangGraph 便依該規則處理更新。 
- 未更新的欄位保留原值。

執行到下個節點時，LangGraph 再依該節點的輸入 schema，從 Channel 中取得對應的欄位值。

建立圖時，只要傳入主要的 `OverallState`。
各節點的輸入 schema，則在 `add_node()` 時由 LangGraph 推斷或明確指定。


![Multiple Schemas 的狀態資料流。建圖時註冊 text、local_data 與 exec_timestamp。執行時，node_2 讀取 text 並回傳局部更新。LangGraph 更新私有欄位後，node_3 依 LocalState 取得欄位並回傳新的 text。](img/multiple-schemas-state-flow.png)

### 最小範例：兩個節點交換私有資料

沿用先前的 `node_1 → node_2 → node_3 → node_4` 的流程。

在圖中：
- `OverallState` 的 `text` 保存主要文字；
- `LocalState` 的 `local_data` 保存中間結果，
- `node_2` 更新 `local_data`
- `node_3` 讀取 `local_data` 並回傳新的 `text`。

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END


class OverallState(TypedDict):
    text: str


class LocalState(TypedDict):
    local_data: str
    exec_timestamp: Annotated[list[str], operator.add]  # 這個欄位會串接每次執行的時間戳


def node_1(state: OverallState) -> dict:
    # update the OverallState
    return {"text": state["text"].strip()}


def node_2(state: OverallState) -> dict:
    # reverse the text and convert to upper case, then return as local_data
    timestamp_str = datetime.now().isoformat()
    new_text = state["text"][::-1].upper()
    # Update the LocalState 
    return {"local_data": new_text, "exec_timestamp": [timestamp_str]}


def node_3(state: LocalState) -> dict:
    # add the prefix: processed result: to the local_data and return as text
    new_text = f"processed result: {state['local_data']}"
    # Update the OverallState
    return {"text": new_text}


def node_4(state: OverallState) -> dict:
    # Add a period at the end of the text and return as text
    # Update the OverallState
    return {"text": state["text"] + "。"}



# Nodes
builder = StateGraph(OverallState)
builder.add_node("node_1", node_1)
builder.add_node("node_2", node_2, input_schema=OverallState)  # 明確指定輸入型別
builder.add_node("node_3", node_3)  # 從輸入型別 LocalState 註冊 local_data
# builder.add_node("node_3", node_3, input_schema=LocalState)  # 也可明確指定輸入型別
builder.add_node("node_4", node_4)

# Edges
builder.add_edge(START, "node_1")
builder.add_edge("node_1", "node_2")
builder.add_edge("node_2", "node_3")
builder.add_edge("node_3", "node_4")
builder.add_edge("node_4", END)

# Compile & Invoke
graph = builder.compile()
print(graph.invoke({"text": " hello "}))
```

預期輸出：

```text
{'text': 'processed result: OLLEH。'}
```

### LangGraph 如何維護這些欄位？

1. **建圖時註冊欄位。** 
   - `StateGraph(OverallState)` 先註冊 `text`。
   - 加入 `node_3` 時，LangGraph 從第一個參數的型別註記推斷輸入 Schema 為 `LocalState`，再註冊 `local_data`。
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

Input/Output Schema（輸入/輸出架構） 的目的，是為了**解耦「外部溝通介面」與「內部工作狀態」**。

Input Schema 定義了圖表對外接收的資料格式, 可以視為 Graph 的「輸入介面」。

Input Schema 隱藏了 Graph 內部的複雜 State, 使用者只需要知道提供那些欄位即可。

Output Schema 定義了圖表對外輸出的資料格式, 可以視為 Graph 的「輸出介面」。

因為解耦「外部溝通介面」與「內部工作狀態」，所以即使 Graph 內部的 State 結構改變了，只要 Output Schema 不變，外部使用者就不需要修改程式碼。

![Input Schema 接收 question，Output Schema 回傳 final_answer。Graph 內部新增 chat_history 時，只要輸入與輸出介面維持相容，呼叫端就能沿用原本的程式碼。](img/input-output-schema-purpose.png)

### 舉例說明

我們以前一節的範例為基礎，將 `node_1` 的輸入改成 Input Schema，`node_4` 的輸出改成 Output Schema。

如此，圖的使用者只要知道 Input Schema 與 Output Schema 的欄位即可，無需了解圖內部的 OverallState 與 LocalState 的欄位。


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
        N1 -->|"OverallState"| N2
        N2 -->|"LocalState"| N3
        N3 -->|"OverallState"| N4
    end
    N4 -->|"Output Schema"| END
```

### 指定 Graph 的 Input/Output Schema

在建立 Graph 時，可以指定 Input/Output Schema:

```python
builder = StateGraph(OverallState, input_schema=InputSchema, output_schema=OutputSchema)
```


## 使用 Pydantic Model 定義 Input/Output Schema 

LangGraph API 只會在 Input Node（圖的入口）自動執行 Pydantic 的 `__init__` 驗證。
- 參考 [Use pydantic models for graph state | Use the graph API - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/use-graph-api#use-pydantic-models-for-graph-state)

在最後一個 Node 時，可使用 `llm.with_structured_output(output_schema)` 強制 LLM 的輸出符合 Output Schema。

所以，可在 Input 及 Output Node 使用 Pydantic Model 定義 Input/Output Schema，確保資料格式正確。在內部節點中，則建議使用 TypedDict 定義 LocalState。

在內部節點中，使用 Pydantic Model 會增加執行期效能開銷（Performance Overhead）。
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

注意, 要強迫 Graph 的輸出符合 Output Schema，必須在 `invoke()` 時指定使用 `version="v2"`, 否則 LangGraph 會回傳 dict (`version="v1"`)。

```python
response_2 = graph_2.invoke(input_data, config=config, context=context_data, version="v2")
```

`invoke()` 時指定 `version="v2"`，LangGraph 會回傳 [GraphOutput 物件](https://reference.langchain.com/python/langgraph/types/GraphOutput)。該物件的 `value` 屬性的型態就是 Output Schema 的型別。

```
GraphOutput(value=OutputSchemaPydantic(result='processed result: .CITNADYP ROF TUPNI TSET A SI SIHT。', process_time=0.010119, output_timestamp='2026-12-23T22:57:39.953347'), interrupts=())
```


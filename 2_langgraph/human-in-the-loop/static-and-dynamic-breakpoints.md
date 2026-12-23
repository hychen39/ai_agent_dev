# LangGraph 人工介入: 靜態與動態中斷點

## 學習目標

完成本章後，你應能：

1. 區分靜態斷點與動態中斷的用途、暫停位置及接續方式。
2. 配置 Checkpointer 與 `thread_id`，保存並恢復圖形執行進度。
3. 使用 `get_state()` 檢查靜態斷點，並說明 `update_state(as_node=...)` 對後續路由的影響。
4. 使用 `interrupt(payload)` 與 `Command(resume=answer)` 完成人工審核。
5. 說明動態中斷恢復時的節點重跑行為，並實作依金額決定是否需要人工核准的流程。

(comment: 學習目標內容太細節了，應以主要概念提示即可，細節留在章節內容中。)

## 簡介

人工介入讓 Graph 中斷(interrupt)執行，將控制權交還給呼叫它的外部 Python 程式。

外部程式負責顯示待審資料、取得使用者回答，再呼叫 Graph 接續(resume)流程。

暫停後要能接續執行，需要以下條件：`[1][2]`

1. **Checkpointer**：保存 State 與執行進度的 checkpoint（檢查點），供後續恢復使用。
2. **`thread_id`**：在呼叫設定中識別同一段執行歷程；初次執行與恢復時使用相同的值。

Checkpointer 的資料可放在記憶體或者持久化儲存(例如檔案系統、資料庫)。`[2][4]`


## 一、靜態與動態中斷點

LangGraph 目前提供兩種暫停機制：

- 靜態中斷點 (Static breakpoints): 在節點執行前或後暫停，允許開發者檢查 State 與待執行節點，並決定是否繼續執行。
  - 適用於除錯、逐步觀察。

- 動態中斷點 (Dynamic interrupts): 可**在節點中依條件中斷執行**，之後取得使用者的回覆資料，並將回覆資料回傳給節點，再繼續執行。
  - 適用於人類審核與追問。

兩者特性比較：

| 比較項目 | 靜態斷點 | 動態中斷 |
| :--- | :--- | :--- |
| 建議用途 | 除錯、逐步觀察。 | 人類審核與補充輸入。 |
| 暫停位置 | 節點之前或之後。 | 節點內的 `interrupt(payload)`。 |
| 設定方式 | 編譯時或執行時指定。 | 在節點程式中呼叫。 |
| 待審資料 | 讀取 State 與待執行節點。 | 讀取 `Interrupt.value`(內容為 payload)。 |
| 接續方式 | `graph.invoke(None, config)`。 | `graph.invoke(Command(resume=answer), config)`。 |

適用情境舉例：

| 情境 | 選擇 |
| :--- | :--- |
| 檢查 `tool_node` 執行前的 messages。 | Static breakpoint。 |
| 逐步查看 Agent 的 State，檢查路由是否符合預期。 | Static breakpoint。 |
| 寄出 Email 或執行資料庫 UPDATE 前，要求使用者批准。 | `interrupt()`。 |
| LLM 產生 SQL 後，讓使用者檢閱或修改。 | `interrupt()`。 |
| Agent 缺少必要資料，需要使用者補充。 | `interrupt()`。 |
| 高金額採購需要主管核准。 | `interrupt()`。 |

## 二、靜態中斷點：工作原理與實作

靜態斷點可在**節點執行前或完成後**暫停，並將控制權交回外部程式。

### 1. 工作原理：在節點邊界保存進度並接續

在**進入節點**前或**執行節點後**設立中斷點。

#### 指定中斷點

可在編譯 graph 或者 執行 graph 時指定中斷點。

編譯 graph 指定**固定**中斷點，使用 [`stateGraph.compile(interrupt_before, interrupt_after)`](https://reference.langchain.com/python/langgraph/graph/state/StateGraph/compile)

- `interrupt_before: All | list[str] | None = None`：指定要在執行前暫停的節點名稱清單。
- `interrupt_after: All | list[str] | None = None`：指定要在執行後暫停的節點名稱清單。

若想要在**呼叫時**指定中斷點，使用 [`graph.invoke(interrupt_before, interrupt_after)`](https://reference.langchain.com/python/langgraph/pregel/main/Pregel/invoke) 

- ###### `interrupt_before: All | Sequence[str] | None = None`: 指定要在執行前暫停的節點名稱清單。
- `interrupt_after: All | Sequence[str] | None = None`: 指定要在執行前或後暫停的節點名稱清單。 

到達斷點時，Graph 暫停，透過 Checkpointer 保存狀態與執行進度，再將控制權交回外部程式。`[1][2]`

中斷點的有效範圍：
- 持續有效: 編譯時設定的斷點會沿用至後續呼叫；若路由再次到達該斷點，圖形會再次暫停。
- 單次有效: 只在 `invoke()` 傳入的斷點設定則適用於該次呼叫，需要時應在後續呼叫再次指定。[1]


#### 外部程式取得目前狀態與待執行節點

Graph 暫停後，外部程式可使用 `graph.get_state(config)` 取得目前 State 與待執行節點。`config` 中必須提供 thread id, 以取得相對應的 checkpoint. 

##### 取得目前狀態

[`graph.get_state(config)`](https://docs.langchain.com/oss/python/langgraph/checkpointers#get-state) 可取得狀態快照 `StateSnapshot` 物件。

`StateSnapshot` 物件的兩個屬性可分別別告知目前 Graph 的狀態與下一個待執行節點：
  - `stateSnapshot.values` 是 State 資料
  - `stateSnapshot.next` 是下一批待執行節點名稱的 tuple。

##### 修改狀態

若要修改 State，則使用 [`graph.update_state(config, values, as_node=...)`](https://docs.langchain.com/oss/python/langgraph/checkpointers#update-state)。它會寫入狀態更新並建立新 checkpoint。
  - 參數`as_node` 指定將這次狀態更新視為由哪個節點產生，影響後續路由。這是一個選項參數。省略時，LangGraph 會自動推斷下個執行節點。`[2][5]`

修改狀態時，使用 dict 指定要更新的欄位與值, 做為 `values` 的引數，執行狀態的 partial update。

##### 繼續執行

更新完後，外部程式使用同一個 `thread_id` 再次呼叫 `invoke(None, config)`，即可從 checkpoint 記錄的待執行節點接續流程。
- `None` 表示此次不提交新的 State 輸入。[1]

##### 整體流程

以文件的「生成 → 審核 → 發布」的三個節點為例，若設定在**審核節點**之前暫停，資料流如下：

```text
「生成」節點完成並回傳 State 更新
              ↓
執行器發現「審核」節點有 interrupt_before 設定
              ↓
保存 checkpoint，此時「審核」節點尚未執行
              ↓
外部程式讀取 State 
              ↓
外部程式可修改 State
              ↓
invoke(None, 同一 thread_id)
              ↓ (恢復暫停前的 State 與執行進度)
執行「審核」節點，接續執行「發布」節點
```

![靜態中斷點的工作原理：外部程式設定中斷點、啟動 Graph、讀取與更新 State，並使用同一 thread_id 恢復執行。](img/static-breakpoints-workflow.png)



### 2. 文案審核範例

本例示範如何在靜態斷點檢查、修改 State，並接續執行 Graph。

#### 圖形結構

文案審核的 graph 結構如下:

```mermaid
graph LR
    START --> ai_generate
    ai_generate --> review_anchor
    review_anchor -->|approved=True| publish_content
    review_anchor -->|approved=False| ai_generate
    publish_content --> END
```

Graph 中，加入了一空節點 `review_anchor`，做為 graph 中斷時所處的節點。

條件邊從此處依 `approved` 的結果選擇發布或重寫。

為何不在 `publish_content` 前中斷？
因為 resume graph 時，會從中斷點的節點重新執行。
若中斷點在 `publish_content` 前，會再次執行 `publish_content`，就會重複發佈了。
此外，也無法加入 conditional edge，因為 `publish_content` 只會有一個輸入邊。

#### 核准類型

人工審核輸入包含核准、修改與拒絕：

- 核准：修改狀態的 `approved` 為 `True`。之後，刊出內容。
- 修改：修改狀態的 `content`，並將 `approved` 設為 `True`。之後，刊出修改內容。
- 拒絕：修改狀態的 `approved` 為 `False`，並輸入 `feedback`，回到 `ai_generate` 重新生成文案。

#### 程式碼

##### 建立狀態、節點函式與條件路由

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver

# 定義 graph 的 State
class ContentState(TypedDict):
    content: str
    approved: bool
    feedback: str
    published: bool

# 定義節點函式
def ai_generate(state: ContentState) -> dict:
    # 模擬 LLM：以退回意見組成新版文案。
    content = "【模擬草稿】特價優惠中！快來購買。"
    if state["feedback"]:
        content = f"【模擬修訂】依意見「{state['feedback']}」調整優惠文案。"
    return {"content": content, "approved": False}

def review_anchor(state: ContentState) -> dict:
    # 空節點：標示審核位置；暫停由編譯時的 interrupt_before 設定觸發。
    return {}

def publish_content(state: ContentState) -> dict:
    print("模擬發布：", state["content"])
    return {"published": True}

# 定義條件路由函式
def route_after_review(state: ContentState) -> str:
    return "publish" if state["approved"] else "retry"
```

##### 組建圖形
```python
# 組建圖形
builder = StateGraph(ContentState)
builder.add_node("ai_generate", ai_generate)
builder.add_node("review_anchor", review_anchor)
builder.add_node("publish_content", publish_content)
builder.add_edge(START, "ai_generate")
builder.add_edge("ai_generate", "review_anchor")
builder.add_conditional_edges(
    "review_anchor", route_after_review,
    {"publish": "publish_content", "retry": "ai_generate"},
)
builder.add_edge("publish_content", END)
```

##### 編譯圖形並設定靜態斷點

```python
# 編譯圖形，並設定 Checkpointer 與靜態斷點。
app = builder.compile(
    checkpointer=InMemorySaver(), 
    # 設定靜態斷點：在 review_anchor 前暫停，等待外部程式更新 State。
    interrupt_before=["review_anchor"],
)
config = {"configurable": {"thread_id": "static_demo"}}
```

![](img/26-Dec-23-10-10-22.png)

##### 執行圖形

第一次執行，傳入圖形的初始狀態

```python
# 初始執行：生成草稿後暫停，等待人類審核。
app.invoke({
    "content": "", "approved": False, "feedback": "", "published": False,
}, config)

# 到達中斷點停止，外部程式(graph client)可讀取 graph state，確認下一個待執行節點為 review_anchor。
assert app.get_state(config).next == ("review_anchor",)
```

##### 取得目前的狀態

```python
# 取得目前的狀態
current_state = app.get_state(config)
print("目前狀態：", current_state.values)
```

##### 更新狀態

```python
# 第一次審核：Reject。視為 review_anchor 已產生更新，接續其條件路由。
app.update_state(config, {
    "approved": False, "feedback": "請強調活動期限",
}, as_node="review_anchor")
```

##### 再次執行

```python

# 繼續執行，依退回意見重新生成。
app.invoke(None, config)
```

##### 第二次中斷：再次審核

檢視目前狀態並再次更新狀態，這次模擬核准。

更新後，接續執行，直到抵達 END。

```python
# 再次中斷：生成新稿後再次停在 review_anchor。
snapshot = app.get_state(config)
assert snapshot.next == ("review_anchor",)
assert snapshot.values["published"] is False
print("再次待審：", snapshot.values["content"])

# 第二次審核：Edit，同時核准修改後的內容。
app.update_state(config, {
    "content": "優惠至本週日止，歡迎選購。", "approved": True,
})
# 繼續執行，模擬發布後抵達 END。
app.invoke(None, config)

# Graph 結束，檢查狀態。
assert app.get_state(config).values["published"] is True
assert app.get_state(config).next == ()
```

### 3. 典型程式樣態

前述範例的程式樣態包含數個主要部分：
- 定義 State、
- 節點函式，其中，使用一個空節點做為中斷點的標記，
- 條件路由函式
- 組建圖形
- 編譯圖形時指定 Checkpointer 與靜態斷點
- 執行圖形
- 遇到中斷點時，外部程式可讀取 State 與待執行節點，並更新 State
- 再次呼叫 `invoke()` 從中斷點接續執行。Graph 會從所在的節點重新執行(該結點的程式碼會再次執行)

```python
# State
class State(TypedDict):
    ...

# Node function
def node_fn(state: State) -> dict:
    ...

# Empty node function for static breakpoint
def empty_node(state: State) -> dict:
    return {}

# Edge function
def route_fn(state: State) -> str:
    ...

# Build the graph
builder = StateGraph(State)

# Add nodes
builder.add_node("node1", node_fn)
...

# Add normal and conditional edges
builder.add_edge(START, "node1")
...
builder.add_conditional_edges("nodeN", route_fn, {
    "path1": "nodeX", "path2": "nodeY",
})

# Compile the graph with a checkpointer to save the state
# Also specify the nodes where you want to interrupt before/after execution
app = builder.compile(checkpointer=InMemorySaver(),
    interrupt_before=["nodeN"],
    interrupt_after=["nodeM"],)

# Invoke the graph with initial state and a thread_id
config = {"configurable": {"thread_id": "static_demo"}}
initial_state = {...}

# 執行至編譯時設定的斷點
app.invoke(initial_state, config)

# 中斷後，會接續執行的程式

# Get the state and next node after the breakpoint
snapshot = app.get_state(config)
next_node_names = snapshot.next  # 待執行節點名稱
...
# 必要時更新狀態
app.update_state(config, {"key": "value"})

# Continue execution from the breakpoint
app.invoke(None, config)

# 如果有其他中斷點，會再次暫停
# 如果沒有中斷點，會執行到 END
```


## 三、動態中斷：工作原理與實作

當要在節點內提出問題，並在取得人工回答後再繼續執行，則使用動態中斷。

典型的情況是在產生工具呼叫(tool call)後，執行工具之前產生中斷，讓使用者介入，決定是否要執行工具呼叫，或修改工具呼叫的參數。


### 1. 工作原理：節點內中斷，恢復時重跑節點

程序:

1. 在節點內呼叫 `interrupt(payload)`，會暫停圖形，將 `payload` 交給外部程式。
   - `payload` 是交給外部程式的問題或待審資料，**必須可序列化為 JSON**。

例如:

```json
{
        "action_required": "審查文案",
        "content": state["content"],
        "actions": ["approve", "edit", "reject"],
        "feedback": state["feedback"]}
```

開發者可以自訂 payload 的內容, 不必使用 LangChain 的 [ReviewConfig](https://reference.langchain.com/python/langchain/agents/middleware/human_in_the_loop/ReviewConfig) 物件。前述物件只有在使用 LangChain 的 Human-in-the-loop middleware 時才需要。

2. 外部程式取得 `payload` 後，顯示給人類使用者，並等待其決策。
   - 開發者可能要自行實作如何顯示 payload 與取得使用者回答的程式碼

3. 外部程式取得人類回答後，以 `Command(resume=answer)` 恢復執行；其中的 `answer` 會成為節點內 `interrupt()` 的回傳值。`[1][7]`

開發者可以自訂 answer 的內容, 不必使用 LangChain 的 `ApproveDecision`, `EditDecision`, `RejectDecision`, 或 `ResponseDecision` 物件。前述物件只有在使用 LangChain 的 Human-in-the-loop middleware 時才需要。


```mermaid
sequenceDiagram
    participant Node as LangGraph 節點
    participant Graph as Graph 執行器／Checkpointer
    participant Client as 外部程式
    participant Human as 人類使用者

    Node->>Graph: interrupt(payload)
    Note right of Node: payload 為可 JSON 序列化的資料
    Graph-->>Client: 暫停執行並回傳 Interrupt.value（payload）
    Client->>Human: 顯示問題或待審內容
    Human-->>Client: 提交 answer
    Client->>Graph: invoke(Command(resume=answer), config)
    Graph->>Node: 從節點開頭重新執行
    Node->>Graph: 再次到達 interrupt(payload)
    Graph-->>Node: interrupt() 回傳 answer
    Node-->>Graph: 依 answer 處理並回傳 State 更新
    Graph-->>Client: 繼續後續圖形流程
```

我們將先前的靜態中斷點範例改成動態中斷點，在「審核節點」中呼叫 `interrupt(payload)`，並將 payload 交給外部程式。


```text
生成草稿 → 審核節點呼叫 interrupt(payload)
                     ↓
                invoke() 返回
                     ↓
                外部程式讀取 payload
                     ↓
             外部程式取得人類回答
                     ↓
    外部程式 invoke(Command(resume=answer), 同一 thread_id)
                     ↓
           Graph 從審核節點的開頭重新執行
                     ↓
         節點內的 interrupt() 回傳 answer，
                     ↓
                執行其他程式碼
                     ↓
                節點回傳更新的狀態
                     ↓
             條件邊選擇發布或退回
```

中斷會結束本次圖形呼叫，將控制權交回外部程式。

顯示審核畫面、等待使用者操作與提交回答，都是外部程式的責任。[1]

本節範例由外部程式以 `invoke(Command(resume=answer), config)` 提交人工回答，再由審核節點解讀回答並回傳 State 更新。

#### 人工介入節點的典型程式樣態

以下為結構示意：

```python
from langgraph.types import interrupt

def human_review_node(state: State) -> dict:
    # 1. 以 State 中的草稿建立待審資料。
    payload = {"content": state["content"]}
    # 2. 暫停；恢復時取得外部程式提供的回答。
    # 當 resume 時，interrupt() 會回傳外部程式提供的 answer, 不會再次中斷。
    answer = interrupt(payload)
    
    # 以下的程式要負責處理人工回覆
    # 3. 依應用程式約定的 action 決定 State 更新。
    if answer.get("action") == "approve":
        ...  # 省略：回傳核准狀態。
    elif answer.get("action") == "edit":
        ...  # 省略：回傳修改稿與核准狀態。
    else:
        ...  # 省略：回傳退回狀態與意見。
```

#### 中斷後處理 payload 與回覆的外部程式典型樣態

Invoke graph, 當產生動態中斷，控制權會交回外部程式。

```python
from langgraph.types import Command

# 初次執行
config = {"configurable": {"thread_id": "dynamic_demo"}}
initial_state = {...}
result = graph.invoke(initial_state, config)
```

`invoke()` 回傳的內容為 Graph 的 State 與 interrupts:

```json
{ "state_field_1": "value1", 
  "state_field_2": "value2",... 
  "__interrupt__": [
    Interrupt(value=payload)
  ]
}
```

從 `response["__interrupt__"]` 取得 `Interrupt` 物件清單。
針對特定 `Interrupt`，取其 `.value` 屬性，即為節點呼叫 `interrupt(payload)` 時提供的 payload。


```python 
# 產生中斷後，invoke() 回傳的結果包含 State 欄位與 __interrupt__ 中的 Interrupt 物件序列
# 取得 interrupt 的 payload
payload = result["__interrupt__"][0].value
```

渲染 UI 或要求使用者輸入，取得人工回答。

```python
# 渲染 UI 或要求使用者輸入，取得人工回答
# 假設 render_ui() 會顯示 payload 的內容，並等待使用者輸入，並以 dict 回傳回答。
human_respond = render_ui(payload)
```

繼續執行圖形，傳入 `Command(resume=human_respond)`. LangGraph 會從中斷節點的開頭重新執行. 

```python
# 繼續執行圖形，將人工回答傳回節點
result_2 = graph.invoke(Command(resume=human_respond), config)
```

#### 繼續執行

LangGraph 會從中斷節點的開頭重新執行. 
遇到先前的 `interrupt()` 時，該函式會回傳外部程式提供的 `human_respond`，而不會再次中斷。

所以，在 `interrupt()` 之後的程式碼應負責處理人工回答，並回傳更新的 


### 2. 最小範例

以下 Graph 只有一個節點 `approval_node`，在節點內呼叫 `interrupt()`，等待使用者核准或拒絕:

```
Start --> approval_node --> End
```

建立 State Schema 與節點函式，並編譯圖形。

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.types import interrupt, Command
from langgraph.checkpoint.memory import InMemorySaver

class State(TypedDict):
    text: str
    approved: bool

def approval_node(state: State) -> dict:
    print("進入審核節點")  # 恢復時會再次執行，用來觀察節點重跑。
    # User 會回傳 True 或 False，表示是否核准。
    approved = interrupt({
        "question": "是否核准這份文案？",
        "text": state["text"],
    })
    print("取得回答：", approved)
    
    # 依回答更新 State
    return {"approved": approved}

builder = StateGraph(State)
builder.add_node("approval", approval_node)
builder.add_edge(START, "approval")
builder.add_edge("approval", END)

# 要使用 checkpointer 才能在中斷後恢復執行。
app = builder.compile(checkpointer=InMemorySaver())
```

呼叫圖形時，設定 `thread_id`，第一次呼叫會在 `interrupt()` 暫停。

使用者會回答 `True` 或 `False`，表示是否核准。

之後, 再次呼叫同一圖形，傳入 `Command(resume=answer)`，`interrupt()` 會回傳使用者的回答，並繼續執行。

```python
# 設定 thread_id
config = {"configurable": {"thread_id": "approval_principle_demo"}}

# 第一次呼叫：在 interrupt() 暫停，回傳待審資料。
result = app.invoke({"text": "本週優惠至週日止。", "approved": False}, config)
print("待審資料：", result["__interrupt__"][0].value)

# 外部取得人類回答後，再次呼叫同一圖形。
human_answer = True
final = app.invoke(Command(resume=human_answer), config)
```

上述程式的執行順序如下：`[1][7]`

1. **首次進入節點**：印出「進入審核節點」。`interrupt()` 尚無對應回答，觸發中斷；本次不會執行後面的 `print()` 與 `return`。

2. **中斷並將 Payload 交給外部**：LangGraph 保存可恢復的執行資料，返回控制權給外部。
   - 此時 `invoke()` 回傳含有 State 欄位與 `__interrupt__` 的字典。
   - `__interrupt__` 是 `Interrupt` 物件的序列；本例取第一個物件，其 `.value` 為節點呼叫 `interrupt()` 時提供的 payload。

3. **外部提交回答**：`Command(resume=human_answer)` 帶回回答，執行設定中的同一個 `thread_id` 讓 Checkpointer 找到原本的歷程。
   - `True` 值為 `interrupt()` 的回傳值。

4. **重新進入節點**：再次印出「進入審核節點」。程式到達對應的 `interrupt()` 時，取得已提供的 `True`，賦值給 `approved`，接著執行後面的程式。

5. **更新 State 並前進**：節點回傳 `{"approved": True}` 將回答寫入 State，之後依圖形的邊執行，抵達 `END`。

因此，**恢復的起點是中斷節點的開頭**。Resume 時，Checkpointer 取出先前的 checkpoint 資料，Python 函式的區域變數則會在重跑時重新建立。

### 3. 人工中斷結點的注意事項

中斷之前的操作應能安全重複。
會產生「副作用」的程式碼應放到 `interrupt()`之後。
- 例如: 寄信或建立訂單等副作用程式應放到 `interrupt()` 之後，避免在中斷後重跑時重複執行。
- 更好的做法是將副作用程式碼應放到核准後的獨立節點，並依業務需求處理重試去重。`[1][6]`

在 `interrupt()` 之後的程式碼應負責解析並處理人工回答，並回傳更新的 State。之用，讓 LangGraph 依更新後的狀態去決定下一個節點的執行路徑。


## 四. 文案審核範例：退回重寫後修改發布

### 文案審核的人工回覆契約

先訂定中斷的 payload、人工回答 answer 的欄位，與節點回傳的 State 更新欄位。

Payload 的欄位如下：

```json
{
  "action_required": "審查文案",
  "content": "【模擬草稿】特價優惠中！快來購買。",
  "allowed_actions": ["approve", "edit", "reject"],
  "feedback": ""}
```

人工回答的欄位:

- `action`: 
  - `approve`：核准
  - `edit`：修改後核准
  - `reject`：退回重寫
- `content`: 
  - 在 `edit` 時提供修改後的文案。
  - 在 `approve` 或 `reject` 時可省略，沿用原稿。
- `feedback`:
  - 在 `reject` 時提供退回意見。

人工回答的格式與節點回傳的更新對照如下表:

| 人工回答 | 審核節點回傳的更新 | 後續路徑 |
| :--- | :--- | :--- |
| `{"action": "approve"}` | `{"approved": True}` | 發布目前文案。 |
| `{"action": "edit", "content": "修改稿"}` | `{"approved": True, "content": "修改稿"}` | 發布修改稿。 |
| `{"action": "reject", "feedback": "退回意見"}` | `{"approved": False, "feedback": "退回意見"}` | 依意見重寫，再次審核。 |
| 非字典或無法辨識的 `action` | `{"approved": False, "feedback": "未收到有效回覆"}` | 依同一條退回路徑重寫，再次審核。 |

文案審核流程如下：

```mermaid
graph LR
    START --> ai_generate
    ai_generate --> review_anchor
    review_anchor -->|approved=True| publish_content
    review_anchor -->|approved=False| ai_generate
    publish_content --> END
```

`ai_generate` 使用固定字串模擬生成；`review_anchor` 提供草稿並接收人工決策；`publish_content` 以列印模擬發布。

### （1）定義狀態、節點與條件路由

大部分的程式與第二節相同，但是需要改寫 `review_anchor` 節點，改為在節點內呼叫 `interrupt(payload)`，並依人工回答更新 State。

以下沿用第二節的 `ContentState`、`ai_generate`、`publish_content` 與 `route_after_review`，省略其重複定義。

改寫審核節點如下:

```python
from langgraph.types import interrupt, Command

def review_anchor(state: ContentState) -> dict:
    # 節點內呼叫 interrupt()，將 payload 交給外部程式。
    payload = {
        "action_required": "審查文案",
        "content": state["content"],
        "allowed_actions": ["approve", "edit", "reject"],
        "feedback": state["feedback"],
    }
    human_decision = interrupt(payload)

    # 恢復時，interrupt() 回傳外部程式提交的決策。
    if isinstance(human_decision, dict):
        action = human_decision.get("action")
        feedback = human_decision.get("feedback", "")
        content = human_decision.get("content", state["content"])
        if action == "approve":
            return {"approved": True}
        elif action == "edit":
            return {"approved": True, "content": content}
        elif action == "reject":
            return {"approved": False, "feedback": feedback}

    return {"approved": False, "feedback": "未收到有效回覆"}
```

`interrupt(payload)` 會暫停圖形，將 `payload` 交給外部程式。

外部程式取得 `payload` 後，顯示給人類使用者，並等待其決策。

決策提交後，外部程式呼叫 `invoke(Command(resume=human_decision), config)`，將回答傳回節點。

`human_decision` 是可序列化為 JSON 的字典。例如，修改後核准的回答為：

```json
{
    "action": "edit",
    "content": "優惠至本週日止，歡迎選購。"
}
```


### （2）第一次呼叫：生成初稿並提出審核

以下重新建立圖形，並執行。

`review_anchor` 節點內的 `interrupt()` 觸發暫停。

```python
...
app = builder.compile(checkpointer=InMemorySaver())

config = {"configurable": {"thread_id": "dynamic_interrupts"}}
initial_state = {
    "content": "", "approved": False, "feedback": "", "published": False,
}
result = app.invoke(initial_state, config=config)
print(result)
```

回覆的結果包含 State 與 `__interrupt__`，其中 `__interrupt__` 為 `Interrupt` 物件清單，包含中斷時的 payload 與 ID：

```json
{'content': '【模擬草稿】特價優惠中！快來購買。',
 'approved': False,
 'feedback': '',
 'published': False,
 '__interrupt__': [Interrupt(value={'action_required': '審查文案', 'content': '【模擬草稿】特價優惠中！快來購買。', 'actions': ['approve', 'edit', 'reject'], 'feedback': ''}, id='...')]}
```

前四個欄位為暫停時的 State，包含初始值與已完成節點的更新。此時審核節點尚未回傳更新。

- `__interrupt__` 為 `Interrupt` 物件清單，包含中斷時的 payload 與 ID。
  
- `result.get("__interrupt__")[0].value` 取得節點呼叫 `interrupt()` 時的 payload，供外部程式顯示給人類使用者。

### （3）第一次回答：退回並要求重寫

外部程式模擬人工審查，決定退回並要求重寫。

以字典回傳人工決策 `{"action": "reject", "feedback": "請強調活動期限"}`

呼叫 graph 的 `invoke(Command(resume=decision_1), config)` 繼續執行，並將回答傳回節點內。

```python
# 人工審核決策：退回並要求重寫
decision_1 = {"action": "reject", "feedback": "請強調活動期限"}
# 繼續執行，會從 review_anchor 開頭重新執行，interrupt() 回傳 decision_1。
result = app.invoke(Command(resume=decision_1), config=config)
```

這次呼叫依序完成：

1. `review_anchor` 重跑，`interrupt()` 回傳 `decision_1`。
2. 節點回傳 `approved=False` 與 `feedback`，由 LangGraph 更新 State。
3. 條件邊選擇 `retry`，`ai_generate` 依意見產生新版文案。
4. 圖形再次進入 `review_anchor`，提出新的中斷，將新版交給外部程式。

### （4）第二次回答：修改並核准發布

接著模擬人工修改後核准，外部程式以 `{"action": "edit", "content": "優惠至本週日止，歡迎選購。"}` 回傳。

```python
decision_2 = {"action": "edit", "content": "優惠至本週日止，歡迎選購。"}
final = app.invoke(Command(resume=decision_2), config=config)
print(final)

```

因為 `action` 為 `edit`，所以節點回傳 `approved=True` 與修改後的 `content`。

此時，Graph 依條件邊選擇 `publish_content`，模擬發布修改稿，並將 `published` 設為 `True`。
之後，流程抵達 `END`，圖形執行完成。

`edit` 只更新 `content` 與 `approved`，所以最終 State 的 `feedback` 仍保留前一次退回意見。

預期最終 State：

```json
{'content': '優惠至本週日止，歡迎選購。',
 'approved': True,
 'feedback': '請強調活動期限',
 'published': True}
```

## 參考資料

以下為 LangGraph 官方文件與原始碼，查核日期：2026-09-16。

1. [Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)：動態中斷、`Command(resume=...)`、多中斷配對、輸入驗證、節點重跑與靜態斷點。
2. [Checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers)：checkpoint、StateSnapshot、`thread_id` 與 `update_state()`。
3. [Graph API overview](https://docs.langchain.com/oss/python/langgraph/graph-api)：State 更新、節點、固定邊與條件邊的執行規則。
4. [Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)：記憶體保存與跨程序重啟保存的差異。
5. [Use time-travel — From a specific node](https://docs.langchain.com/oss/python/langgraph/use-time-travel#from-a-specific-node)：`as_node` 對狀態更新與後繼節點的影響。
6. [LangGraph 官方 types.py](https://github.com/langchain-ai/langgraph/blob/main/libs/langgraph/langgraph/types.py)：`Interrupt`、`StateSnapshot`、`Command`、`interrupt()` 的定義及恢復值配對機制。
7. [Resuming interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts#resuming-interrupts)：同一歷程恢復、回答回傳值及節點重跑。

## 實作練習

### 採購流程：金額超過門檻時，等待主管核准

```text
START → generate_order → approval_node
                              │
                     amount > 100000？
                       /           \
                     否             是
                     ↓              ↓
              approved=True    interrupt() 等待主管
                       \           /
                        ↓         ↓
                     依 approved 選擇路徑
                       /           \
                    True           False
                     ↓              ↓
               execute_order       END
                     ↓
                    END
```

請沿用本章的動態中斷方式，完成上述採購流程。輸入為訂單金額，輸出為核准狀態與是否已執行訂單；`execute_order` 只列印模擬執行結果。

1. 定義 `OrderState`，至少包含 `amount`（金額）、`approved`（是否核准）與 `executed`（是否執行）。
2. `generate_order` 接收輸入金額，將 `approved` 與 `executed` 初始化為 `False`。
3. `approval_node` 在金額不超過 100,000 時直接回傳 `approved=True`；超過門檻時呼叫 `interrupt()`，提供金額與核准問題。
4. 外部程式讀取待審資料，以 `Command(resume=True)` 或 `Command(resume=False)` 模擬主管回答。審核節點將布林回答寫回 `approved`。
5. 條件邊依 `approved` 決定進入 `execute_order` 或 `END`。`execute_order` 列印金額並回傳 `executed=True`。
6. 使用 Checkpointer；每個測試情境使用不同的 `thread_id`，同一情境的初次執行與恢復則沿用相同 ID。

以以下情境檢查結果：

| 金額 | 是否中斷 | 主管回答 | 最終 `approved` | 最終 `executed` |
| :--- | :--- | :--- | :--- | :--- |
| 50,000 | 否 | 不需回答 | `True` | `True` |
| 100,000 | 否 | 不需回答 | `True` | `True` |
| 150,000 | 是 | `True` | `True` | `True` |
| 150,000 | 是 | `False` | `False` | `False` |

對於超過門檻的情境，先確認初次呼叫回傳待審資料且 `executed=False`，再提交回答。完成後，說明金額判斷、人工回答與條件路由各由哪個元件負責。

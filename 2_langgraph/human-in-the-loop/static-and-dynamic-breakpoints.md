# LangGraph 人工介入: 靜態與動態中斷點

## 學習目標

完成本章後，你應能：

1. 區分靜態斷點與動態中斷的用途、暫停位置及接續方式。
2. 配置 Checkpointer 與 `thread_id`，保存並恢復圖形執行進度。
3. 使用 `get_state()` 檢查靜態斷點，並說明 `update_state(as_node=...)` 對後續路由的影響。
4. 使用 `interrupt(payload)` 與 `Command(resume=answer)` 完成人工審核。
5. 說明動態中斷恢復時的節點重跑行為，並實作依金額決定是否需要人工核准的流程。

## 前提條件

人工介入讓 Graph 暫停執行，將控制權交還給呼叫它的外部 Python 程式。外部程式負責顯示待審資料、取得使用者回答，再呼叫 Graph 接續流程。

暫停後要能接續執行，需要以下條件：[1][2]

1. **Checkpointer**：保存 State 與執行進度的 checkpoint（檢查點），供後續恢復使用。
2. **`thread_id`**：在呼叫設定中識別同一段執行歷程；初次執行與恢復時使用相同的值。

Checkpointer 的資料可放在記憶體或者持久化儲存(例如檔案系統、資料庫)。[2][4]


## 一、靜態與動態中斷點

LangGraph 目前提供兩種暫停機制：

- 靜態中斷點 (Static breakpoints): 在節點執行前或後暫停，允許開發者檢查 State 與待執行節點，並決定是否繼續執行。
  - 適用於除錯、逐步觀察。
- 動態中斷點 (Dynamic interrupts): 可在節點中依條件中斷執行，之後取得使用者的回覆資料，並將回覆資料回傳給節點，再繼續執行。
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

## 二、靜態斷點：工作原理與實作

靜態斷點可在節點執行前或完成後暫停，並將控制權交回外部程式。

它適合逐步除錯與觀察 State；正式的人類審核流程建議使用動態中斷（`interrupt()`）。[1]

### 1. 工作原理：在節點邊界保存進度並接續

指定中斷點時，可在 `compile()` 或 `invoke()` 傳入以下參數：

- `interrupt_before`：指定要在執行前暫停的節點名稱清單。
- `interrupt_after`：指定要在執行後暫停的節點名稱清單。

到達斷點時，Graph 暫停，透過 Checkpointer 保存狀態與執行進度，再將控制權交回外部程式。[1][2]

外部程式可執行以下操作：

- [`graph.get_state(config)`](https://docs.langchain.com/oss/python/langgraph/checkpointers#get-state)：取得狀態快照；`.values` 是 State 資料，`.next` 是下一批待執行節點名稱的 tuple。

- [`graph.update_state(config, values, as_node=...)`](https://docs.langchain.com/oss/python/langgraph/checkpointers#update-state)：寫入狀態更新並建立新 checkpoint。`as_node` 指定將這次更新視為由哪個節點產生，影響後續路由。[2][5]

外部程式再次呼叫 `invoke(None, config)`，並沿用同一個 `thread_id`，即可從 checkpoint 記錄的待執行節點接續流程。`None` 表示此次不提交新的 State 輸入。[1]

- `interrupt_before`：指定節點尚未執行，恢復後執行該節點。
- `interrupt_after`：指定節點已完成，恢復後執行後續節點。

以「生成 → 審核 → 發布」為例，若設定在**審核節點**之前暫停，資料流如下：

```text
生成節點完成並回傳 State 更新
              ↓
執行器發現審核節點有 interrupt_before 設定
              ↓
保存 checkpoint，審核節點尚未執行
              ↓
外部程式讀取 State 與待執行節點
              ↓
invoke(None, 同一 thread_id)
              ↓ (恢復暫停前的 State 與執行進度)
執行審核節點，依圖形路由繼續
```

中斷點的有效範圍：
- 持續有效: 編譯時設定的斷點會沿用至後續呼叫；若路由再次到達該斷點，圖形會再次暫停。
- 單次有效: 只在 `invoke()` 傳入的斷點設定則適用於該次呼叫，需要時應在後續呼叫再次指定。[1]

### 2. 典型程式樣態

以下為結構示意，省略匯入、State 欄位、節點實作與部分連線。

外部程式先檢查暫停狀態，再視需要寫入更新，最後接續執行；

完整可執行範例見下一節。

```python
# State
class State(TypedDict):
    ...

# Node function
def node_fn(state: State) -> dict:
    ...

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
# 必要時更新狀態；as_node="nodeN" 會將 nodeN 視為已產生更新，接續其後繼路由。
app.update_state(config, {"key": "value"}, as_node="nodeN")

# Continue execution from the breakpoint
app.invoke(None, config)

# 如果有其他中斷點，會再次暫停
# 如果沒有中斷點，會執行到 END
```

### 3. 文案審核範例

文案審核流程如下：

```mermaid
graph LR
    START --> ai_generate
    ai_generate --> review_anchor
    review_anchor -->|approved=True| publish_content
    review_anchor -->|approved=False| ai_generate
    publish_content --> END
```

本例沿用文案審核情境，示範如何在靜態斷點檢查及修改 State。

`review_anchor` 是不執行業務操作的空節點，用來標示審核位置。條件邊從此處依 `approved` 選擇發布或重寫。

為何不在 `publish_content` 前中斷？
因為 resume graph 時，會從中斷點的節點重新執行，若中斷點在 `publish_content` 前，會再次執行 `publish_content`，就會重複發佈了。
此外，也無法加入 conditional edge，因為 `publish_content` 只會有一個輸入邊。


人工審核輸入包含核准、修改與拒絕：

- 核准：修改狀態的 `approved` 為 `True`。之後，刊出內容。
- 修改：修改狀態的 `content`，並將 `approved` 設為 `True`。之後，刊出修改內容。
- 拒絕：修改狀態的 `approved` 為 `False`，並輸入 `feedback`，回到 `ai_generate` 重新生成文案。

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver

class ContentState(TypedDict):
    content: str
    approved: bool
    feedback: str
    published: bool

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

def route_after_review(state: ContentState) -> str:
    return "publish" if state["approved"] else "retry"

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

# 設定靜態斷點：在 review_anchor 前暫停，等待外部程式更新 State。
app = builder.compile(
    checkpointer=InMemorySaver(), interrupt_before=["review_anchor"],
)
config = {"configurable": {"thread_id": "static_demo"}}

# 初始執行：生成草稿後暫停，等待人類審核。
app.invoke({
    "content": "", "approved": False, "feedback": "", "published": False,
}, config)

# 到達中斷點停止，外部程式(graph client)可讀取 graph state，確認下一個待執行節點為 review_anchor。
assert app.get_state(config).next == ("review_anchor",)

# 第一次審核：Reject。視為 review_anchor 已產生更新，接續其條件路由。
app.update_state(config, {
    "approved": False, "feedback": "請強調活動期限",
}, as_node="review_anchor")
# 繼續執行，依退回意見重新生成。
app.invoke(None, config)

# 再次中斷：生成新稿後再次停在 review_anchor。
snapshot = app.get_state(config)
assert snapshot.next == ("review_anchor",)
assert snapshot.values["published"] is False
print("再次待審：", snapshot.values["content"])

# 第二次審核：Edit，同時核准修改後的內容。
app.update_state(config, {
    "content": "優惠至本週日止，歡迎選購。", "approved": True,
}, as_node="review_anchor")
# 繼續執行，模擬發布後抵達 END。
app.invoke(None, config)

# Graph 結束，檢查狀態。
assert app.get_state(config).values["published"] is True
assert app.get_state(config).next == ()
```

`as_node` 用來指定：這次外部寫入的狀態更新，要視為由哪一個節點產生。

此處的 `as_node="review_anchor"` 表示是由 `review_anchor` 節點產生的更新，所以會略過 `review_anchor`節點。接著，依更新後的 State 計算條件路由，再於恢復時執行選定的後繼節點。[3][5]

## 三、動態中斷：工作原理與實作

若要在節點內提出問題，並在取得人工回答後再繼續執行，則使用動態中斷。

節點後方的條件邊可依回答決定下一個節點，或回到前一個節點重新生成內容。

### 1. 工作原理：節點內中斷，恢復時重跑節點

動態中斷讓節點在需要外部輸入的位置呼叫 `interrupt(payload)`。

- `payload` 是交給外部程式的問題或待審資料，必須可序列化為 JSON。

外部程式取得人類回答後，以 `Command(resume=answer)` 恢復執行；其中的 `answer` 會成為節點內 `interrupt()` 的回傳值。[1][7]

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

先前的例子可改成如下：

```text
生成草稿 → 審核節點呼叫 interrupt(payload)
                     ↓
           Checkpointer 保存執行資料
                     ↓
        invoke() 返回，外部程式讀取 payload
                     ↓
             外部程式取得人類回答
                     ↓
    invoke(Command(resume=answer), 同一 thread_id)
                     ↓
           從審核節點的開頭重新執行
                     ↓
         interrupt() 回傳 answer，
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
    answer = interrupt(payload)
    # 3. 依應用程式約定的 action 決定 State 更新。
    if answer.get("action") == "approve":
        ...  # 省略：回傳核准狀態。
    elif answer.get("action") == "edit":
        ...  # 省略：回傳修改稿與核准狀態。
    else:
        ...  # 省略：回傳退回狀態與意見。
```

#### 中斷後處理 payload 與回覆的外部程式典型樣態

以下假設 `graph` 已建置，並由應用程式自行實作 `render_ui(payload)`：顯示待審資料、取得回答，再以字典回傳。

```python
from langgraph.types import Command

# 初次執行
config = {"configurable": {"thread_id": "dynamic_demo"}}
initial_state = {...}
result = graph.invoke(initial_state, config)

# 產生中斷後，invoke() 回傳的結果包含 State 欄位與 __interrupt__ 中的 Interrupt 物件序列
# 取得 interrupt 的 payload
payload = result["__interrupt__"][0].value

# 渲染 UI 或要求使用者輸入，取得人工回答
# 假設 render_ui() 會顯示 payload 的內容，並等待使用者輸入，並以 dict 回傳回答。
human_respond = render_ui(payload)

# 繼續執行圖形，將人工回答傳回節點
result_2 = graph.invoke(Command(resume=human_respond), config)

```

### 2. 最小範例：第一次提出問題，第二次取得回答

以下沿用文案審核情境，只保留一個審核節點。

輸入是 `text` 草稿與 `approved` 核准狀態；節點提出問題並將回答寫回 `approved`，外部程式負責讀取問題與傳入回答。此例約定回答為布林值，並用固定的 `True` 模擬人類核准。

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.types import interrupt, Command
from langgraph.checkpoint.memory import InMemorySaver

class ApprovalState(TypedDict):
    text: str
    approved: bool

def approval_node(state: ApprovalState) -> dict:
    print("進入審核節點")  # 恢復時會再次執行，用來觀察節點重跑。
    approved = interrupt({
        "question": "是否核准這份文案？",
        "text": state["text"],
    })
    print("取得回答：", approved)
    return {"approved": approved}

builder = StateGraph(ApprovalState)
builder.add_node("approval", approval_node)
builder.add_edge(START, "approval")
builder.add_edge("approval", END)

# 要使用 checkpointer 才能在中斷後恢復執行。
app = builder.compile(checkpointer=InMemorySaver())

# 設定 thread_id
config = {"configurable": {"thread_id": "approval_principle_demo"}}

# 第一次呼叫：在 interrupt() 暫停，回傳待審資料。
result = app.invoke({"text": "本週優惠至週日止。", "approved": False}, config)
print("待審資料：", result["__interrupt__"][0].value)

# 外部取得人類回答後，再次呼叫同一圖形。
final = app.invoke(Command(resume=True), config)
assert final["approved"] is True
assert app.get_state(config).next == ()
```

上述程式的執行順序如下：[1][7]

1. **首次進入節點**：印出「進入審核節點」。`interrupt()` 尚無對應回答，觸發中斷；本次不會執行後面的 `print()` 與 `return`。

2. **中斷並將 Payload 交給外部**：LangGraph 保存可恢復的執行資料，返回控制權給外部。
   - 此時 `invoke()` 回傳含有 State 欄位與 `__interrupt__` 的字典。
   - `__interrupt__` 是 `Interrupt` 物件的序列；本例取第一個物件，其 `.value` 為節點呼叫 `interrupt()` 時提供的 payload。

3. **外部提交回答**：`Command(resume=True)` 帶回回答，執行設定中的同一個 `thread_id` 讓 Checkpointer 找到原本的歷程。
   - `True` 值為 `interrupt()` 的回傳值。

4. **重新進入節點**：再次印出「進入審核節點」。程式到達對應的 `interrupt()` 時，取得已提供的 `True`，賦值給 `approved`，接著執行後面的程式。

5. **更新 State 並前進**：節點回傳 `{"approved": True}` 才將回答寫入 State，之後依圖形的邊執行；本例直接抵達 `END`。

因此，**恢復的起點是中斷節點的開頭**。Checkpointer 保存圖形執行資料，Python 函式的區域變數則會在重跑時重新建立。

中斷之前的操作應能安全重複；寄信或建立訂單等副作用應放到核准後的獨立節點，並依業務需求處理重試去重。[1][6]

若改傳 `Command(resume=False)`，`interrupt()` 就回傳 `False`，節點仍會完成並寫入回答。本例以 `True` 表示核准、`False` 表示拒絕；兩者都會恢復執行。後續是否發布或重寫，由後文案例的節點與路由決定。回答也可使用 JSON 可序列化的字串、列表或字典，由節點定義及驗證其意義。[7]

### 3. 文案審核範例：退回重寫後修改發布

#### 文案審核的人工回覆契約

我們修改第二節的範例，改使用 `interrupt(payload)` 及 `invoke(Command(resume=answer), config)` 實作人工審核流程。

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

#### （1）定義狀態、節點與條件路由

大部分的程式與第二節相同，但是需要改寫 `review_anchor` 節點，改為在節點內呼叫 `interrupt(payload)`，並依人工回答更新 State。

以下沿用第二節的 `ContentState`、`ai_generate`、`publish_content` 與 `route_after_review`，省略其重複定義。

先匯入動態中斷 API，再改寫審核節點：

```python
from langgraph.types import interrupt, Command

def review_anchor(state: ContentState) -> dict:
    payload = {
        "action_required": "審查文案",
        "content": state["content"],
        "actions": ["approve", "edit", "reject"],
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

`action` 可為 `approve`、`edit` 或 `reject`。本例在 `edit` 未提供 `content` 時沿用原稿，在 `reject` 未提供 `feedback` 時使用空字串。外部介面應依上述契約提供字串欄位。

#### （2）第一次呼叫：生成初稿並提出審核

以下重新建立圖形，將剛改寫的 `review_anchor` 註冊進去，再配置 Checkpointer。此處由節點內的 `interrupt()` 觸發暫停，編譯時不設定靜態斷點。只重新定義 Python 函式，不會替換先前已編譯圖形中的節點。

```python
...
app = builder.compile(checkpointer=InMemorySaver())

config = {"configurable": {"thread_id": "dynamic_interrupts"}}
initial_state = {
    "content": "", "approved": False, "feedback": "", "published": False,
}
result = app.invoke(initial_state, config=config)
print(result)
assert result["__interrupt__"][0].value["content"] == result["content"]
```

預期結果示意（中斷 ID 每次執行可能不同）：

```
{'content': '【模擬草稿】特價優惠中！快來購買。',
 'approved': False,
 'feedback': '',
 'published': False,
 '__interrupt__': [Interrupt(value={'action_required': '審查文案', 'content': '【模擬草稿】特價優惠中！快來購買。', 'actions': ['approve', 'edit', 'reject'], 'feedback': ''}, id='...')]}
```

前四個欄位為暫停時的 State，包含初始值與已完成節點的更新。此時審核節點尚未回傳更新。

- `__interrupt__` 為 `Interrupt` 物件清單，包含中斷時的 payload 與 ID。
  
- `result.get("__interrupt__")[0].value` 取得節點呼叫 `interrupt()` 時的 payload，供外部程式顯示給人類使用者。

#### （3）第一次回答：退回並要求重寫

外部程式模擬人工審查，決定退回並要求重寫。

以字典回傳人工決策: `{"action": "reject", "feedback": "請強調活動期限"}`

呼叫 graph 的 `invoke(Command(resume=decision_1), config)` 繼續執行，並將回答傳回節點內。

```python
# 人工審核決策：退回並要求重寫
decision_1 = {"action": "reject", "feedback": "請強調活動期限"}
# 繼續執行，會從 review_anchor 開頭重新執行，interrupt() 回傳 decision_1。
result = app.invoke(Command(resume=decision_1), config=config)
```

這次呼叫依序完成：

1. `review_anchor` 重跑，`interrupt()` 回傳 `decision_1`。
2. 節點回傳 `approved=False` 與 `feedback`，由 LangGraph 套用到 State。
3. 條件邊選擇 `retry`，`ai_generate` 依意見產生新版文案。
4. 圖形再次進入 `review_anchor`，提出新的中斷，將新版交給外部程式。

#### （4）第二次回答：修改並核准發布

接著模擬人工修改後核准，外部程式以 `{"action": "edit", "content": "優惠至本週日止，歡迎選購。"}` 回傳。

```python
decision_2 = {"action": "edit", "content": "優惠至本週日止，歡迎選購。"}
final = app.invoke(Command(resume=decision_2), config=config)
print(final)
assert final["published"] is True
assert app.get_state(config).next == ()
```

因為 `action` 為 `edit`，所以節點回傳 `approved=True` 與修改後的 `content`。

此時，Graph 依條件邊選擇 `publish_content`，模擬發布修改稿，並將 `published` 設為 `True`。
之後，流程抵達 `END`，圖形執行完成。

`edit` 只更新 `content` 與 `approved`，所以最終 State 的 `feedback` 仍保留前一次退回意見。

預期最終 State：

```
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

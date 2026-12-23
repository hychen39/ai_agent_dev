# Reducer 狀態更新函式

## 學習目標

- 說明 LangGraph 的 Reducer 概念與行為
- 如何為欄位指定 Reducer
- 實作自訂 Reducer
- 使用 LangGraph 內建的 `add_messages` Reducer 管理對話訊息

## 什麼是 Reducer

當多個節點陸續產生結果時，Graph 需要決定如何**更新**共用狀態。

例如：
- 欄位可能只保留最新數值，
- 也可能需要累加所有數值，或保留完整的對話紀錄。

解決方式是為欄位指定**合併規則**，讓每次更新都依相同方式處理。
這個規則稱為 Reducer（縮減器／漸次折疊器），其概念源自函數式程式設計：將多個輸入逐步聚合成一個結果。

在 LangGraph 中，節點回傳狀態更新（Node Update），LangGraph 再依各欄位的 Reducer 規則，將更新套用到目前狀態。

Reducer 的兩個參數, 第一個是目前欄位值(left)，第二個是節點回傳的更新值(right):

```text
欄位的新值 = reducer(目前欄位值 left, 本次更新值 right)
```

Reducer 會回傳合併後的結果。

更新狀態時，節點只需回傳要更新的欄位；未回傳的欄位會保留原值。參考：[Reducers](https://docs.langchain.com/oss/python/langgraph/graph-api#reducers)。

## Reducer 行為

- 未指定 Reducer 的欄位，LangGraph 會以新值覆寫舊值。
- 指定 Reducer 的欄位，LangGraph 會依函式規則合併舊值與更新值。

Reducer 函數例如：

- `operator.add(left, right)`：依型別執行加法，例如整數累加、清單串接。
- `add_messages(left, right)`：依訊息 ID 新增、替換或移除訊息。
- 自訂函式：依開發者定義的規則合併舊值與更新值，例如字串串接、清單合併等。


## 預設行為 - 覆寫

如果欄位只需記錄目前的數值，先前的值就可以由最新結果取代。例如，兩個節點依序產生 `1`、`2`，我們希望最後只留下 `2`。

這種需求可直接使用預設的覆寫規則，不必另外指定 Reducer。

以下用 `current_value` 儲存數值，並讓 Graph 依序執行兩個節點。

```python
from typing import TypedDict
from langgraph.graph import END, START, StateGraph


class State(TypedDict):
    current_value: int


def node_1(state) -> dict:
    return {"current_value": 1}


def node_2(state) -> dict:
    return {"current_value": 2}


sequential_builder = StateGraph(State)
sequential_builder.add_node("node_1", node_1)
sequential_builder.add_node("node_2", node_2)
sequential_builder.add_edge(START, "node_1")
sequential_builder.add_edge("node_1", "node_2")
sequential_builder.add_edge("node_2", END)
sequential_graph = sequential_builder.compile()

r0 = sequential_graph.invoke({"current_value": 0})
print(r0)
```

結果：

```text
{'current_value': 2}
```

`current_value` 依序由 `0` 變成 `1`，再被 `2` 覆寫。

## 預設覆寫的問題

如果兩個平行節點都要把結果寫入同一個欄位，單純覆寫就無法表達如何保留這些結果。
未指定 Reducer 的欄位在同一步驟只能接收一個更新，收到多個更新時會產生錯誤。

以下重現這個問題。
底下 Graph 的流程：先執行 `node_1`，再平行執行 `node_2` 與 `node_3`。
後兩個節點在同一個步驟（super-step）更新 `current_value`。

![node_1 執行後分支至 node_2 與 node_3](img/26-Sep-12-23-39-43.png)

為了比較不同合併規則，後面的範例會共用這個分支流程。

我們用 `assemble_graph()` 建立節點與連線，讓各範例只需更換 State Schema。
- 它接收 builder，回傳編譯完成的 Graph。
  新增的 `node_3` 節點函數回傳數值 `3`。

```python
from langgraph.graph.state import CompiledStateGraph


def node_3(state) -> dict:
    return {"current_value": 3}


def assemble_graph(builder: StateGraph) -> CompiledStateGraph:
    builder.add_node("node_1", node_1)
    builder.add_node("node_2", node_2)
    builder.add_node("node_3", node_3)
    builder.add_edge(START, "node_1")
    builder.add_edge("node_1", "node_2")
    builder.add_edge("node_1", "node_3")
    builder.add_edge("node_2", END)
    builder.add_edge("node_3", END)
    return builder.compile()


graph = assemble_graph(StateGraph(State))
```

呼叫 Graph 時，捕捉預期的 `InvalidUpdateError`，方便繼續執行後面的範例。

```python
from langgraph.errors import InvalidUpdateError

try:
    graph.invoke({"current_value": 0})
except InvalidUpdateError as error:
    print(error)
```

錯誤訊息的關鍵部分：

```text
At key 'current_value': Can receive only one value per step. Use an Annotated key to handle multiple values.
```

本例的衝突來自 `node_2` 與 `node_3` 對同一欄位的更新。
參考：[INVALID_CONCURRENT_GRAPH_UPDATE](https://docs.langchain.com/oss/python/langgraph/errors/INVALID_CONCURRENT_GRAPH_UPDATE)。

## 解決方法

要保留各節點的結果，必須先決定欄位要儲存什麼。
- 如果只需要總數，就將更新值加到目前總數；
- 如果需要查看每個數字，就將更新值加入清單。

接著把這項規則指定為欄位的 Reducer，由 LangGraph 統一套用。

以下保留相同節點與連線，依序示範這兩種需求。

## 為欄位指定 Reducer -- 累加數值

先考慮只需要總數的情境：三個節點分別產生 `1`、`2`、`3`，我們希望最後得到 `6`。因此，每次更新都應與目前的累積值相加。

實作時，將**加法函式**指定為欄位的 Reducer。

Python 的 `Annotated[T, metadata]` 可在型別 `T` 附加 metadata。
LangGraph 讀取這裡的函式，將它設為該欄位的 Reducer。

我們使用 [`operator.add` (Py 中的 operator function)](https://docs.python.org/3/library/operator.html)，它會依據欄位型別執行加法。

`operator.add(left, right)` 相當於 `left + right`，因此整數欄位會累加。參考：[Python Annotated](https://docs.python.org/3/library/typing.html#typing.Annotated)。

```python
import operator
from typing import Annotated


class StateWithReducer(TypedDict):
    current_value: Annotated[int, operator.add]


builder_with_reducer = StateGraph(StateWithReducer)
graph_with_reducer = assemble_graph(builder_with_reducer)

r2 = graph_with_reducer.invoke({"current_value": 0})
print(r2)
```

結果：

```text
{'current_value': 6}
```

`node_1` 的更新先合併為 `0 + 1 = 1`，接著合併 `node_2` 與 `node_3` 的更新，得到 `1 + 2 + 3 = 6`。

State Schema 改變後，要重新建立 builder 並編譯 Graph，後續呼叫才會使用新的 Reducer。

## 自訂 Reducer (Custom Reducer) -- 數字清單

如果需要查看各節點分別產生了哪些數字，希望將初始值與後續數字都保留在清單中，例如 `[0, 1, 2, 3]`。

此時，只有總和就不夠了，必需另外製作 reducer. 

此自訂 reducer 的簽名為: 

```python
def reduce_list(
    left: list[int] | None,
    right: list[int] | int | None,
) -> list[int]:
```

左邊運算子(left)是目前累積的清單；右邊運算子(right)是節點回傳的更新值，可能是整數、清單或 `None`。
函數回傳新的清單，包含目前累積的數字與本次更新的數字。


 `reduce_list()` 的實作如下:


```python
def reduce_list(
    left: list[int] | None,
    right: list[int] | int | None,
) -> list[int]:
    if left is None:
        left = []
    if right is None:
        right = []
    elif isinstance(right, int):
        # 將整數轉成清單, 以便與累積清單合併
        right = [right]
    return left + right

# 測試自訂 reducer
print(reduce_list([1], 0))  # [1, 0]
```

判斷空值要用 `is None`, 因為  `if not right` 也會把整數 `0` 判定為 `false`，使它被轉成空清單而遺失。


接著指定清單型別與 Reducer，再以 `[0]` 作為初始值呼叫 Graph：

```python
class StateCustomReducer(TypedDict):
    current_value: Annotated[list[int], reduce_list]


builder_with_custom_reducer = StateGraph(StateCustomReducer)
graph_with_custom_reducer = assemble_graph(builder_with_custom_reducer)

r3 = graph_with_custom_reducer.invoke({"current_value": [0]})
print(r3)
```

本例結果：

```text
{'current_value': [0, 1, 2, 3]}
```

`list[int]` 描述累積後的欄位型別；整數更新轉成清單的行為由 `reduce_list()` 實作，型別註記本身不會做轉換。清單中的順序也不代表平行節點的完成先後。

## add_messages reducer

### 對話管理的需求

對話紀錄(conversation history)也需要累積，但管理訊息還包含修正舊內容及刪除不需要的紀錄。

單純串接清單會一直加入元素，無法辨識哪一則舊訊息需要更新。

解決方式是用訊息 ID 辨識同一則訊息，再依更新內容決定新增、替換或移除。

LangGraph 提供 `add_messages` Reducer 處理這些操作。

### MessagesState 的 add_messages reducer

<!-- 要讓 Graph 的對話紀錄套用上述規則，可以直接使用內建的訊息狀態結構。 -->

LangGraph 的 `MessagesState` 的 `messages` 欄位已預先指定 `add_messages` reducer。
開發者可直接使用，或繼承它再新增欄位(參考：[MessagesState](https://docs.langchain.com/oss/python/langgraph/graph-api#messagesstate))

`add_messages` 以訊息的 `id` 辨識更新對象。操作時:

- 新 ID 會加入清單，
- 相同 ID 會替換原訊息；
- 傳入 `RemoveMessage` 則移除指定 ID 的訊息。

以下先直接呼叫 `add_messages` Reducer 觀察其行為。

### 加入新的 message

訊息未指定 ID 時，`add_messages` 會為其補上 UUID 字串；也可自行指定 ID。


先建立 「Agent 的開發框架」 對話，並加入一則 AI 回覆，作為待修改的紀錄。

```python
from langgraph.graph import MessagesState
from langgraph.graph.message import add_messages
from langchain_core.messages import AIMessage, HumanMessage

initial_messages = [
    AIMessage(content="Hello! How can I assist you?", name="Model"),
    HumanMessage(
        content="I'm looking for information on the Agent development framework.",
        name="Lance",
    ),
]
```

直接呼叫 `add_messages` 加入新的訊息，並接住回傳的新清單，供後續操作使用。

```python
new_message = AIMessage(
    content="Sure, I can help with that. What specifically are you interested in?",
    name="Model",
)
# 呼叫 add_messages 會依訊息 ID 新增、替換或移除訊息
messages = add_messages(initial_messages, new_message)
print(len(messages))  # 3
```

### 覆寫先前的 message 內容

假設使用者先詢問 「Agent 的開發框架」，之後要把這則提問修正為「Agent 的低代碼開發工具」。
我們希望原訊息的位置與其餘對話都保留，只替換指定訊息的內容。

做法是讓修正後的訊息沿用原訊息的 ID, 然後覆寫原訊息的內容。

覆寫時:
1. 從目前清單取得目標訊息的 ID，
2. 建立新的訊息物件，沿用原 ID 並修改內容，
3. 呼叫 `add_messages` 更新清單。

覆寫依據是 `id`，與 `name` 無關。參考：[add_messages](https://reference.langchain.com/python/langgraph/graph/message/add_messages)。

以下將第二則訊息改成「Agent 的低代碼開發工具」，並保留其餘兩則訊息：

```python
# 取得第二則訊息的 ID
human_message_id = messages[1].id
# 替換訊息內容，沿用原 ID
new_human_message = HumanMessage(
    content="I'm looking for information on Agent low-code development tools.",
    name="Lance",
    id=human_message_id,
)
# 呼叫 add_messages 更新清單
messages = add_messages(messages, new_human_message)
print(len(messages))
print(messages[1].content)
```

結果：

```text
3
I'm looking for information on Agent low-code development tools.
```

### 移除某個 message

多輪對話累積後，可能需要移除較早且不再需要的紀錄。例如，已有三輪問答，現在只想保留最後兩輪。

程序:
1. 先找出要移除的訊息 ID，
2. 建立 `RemoveMessage(id=...)` 物件，表示移除指定訊息的請求
3. 呼叫 `add_messages` 更新清單。


`add_messages` 會回傳移除後的清單, 參考：[Delete messages](https://docs.langchain.com/oss/python/langgraph/add-memory#delete-messages)。


先產生三輪隨機對話，每輪包含一則 HumanMessage 與一則 AIMessage。內容隨機選取，ID 則明確指定。

```python
import random
from langchain_core.messages import RemoveMessage

human_prompts = [
    "Can you help me understand this topic?",
    "What is the next step?",
    "Could you give me an example?",
]
ai_responses = [
    "Of course—here is a concise explanation.",
    "The next step is to review the available options.",
    "Sure, here is an example to get started.",
]
random_messages = [
    message
    for i in range(3)
    for message in (
        HumanMessage(content=random.choice(human_prompts), name="User", id=f"human-{i}"),
        AIMessage(content=random.choice(ai_responses), name="Assistant", id=f"ai-{i}"),
    )
]
```

從同一份清單取得最早兩則訊息的 ID，再傳入移除請求。以下只列出固定的 ID 結果：

```python
remove_message_list = [RemoveMessage(id=m.id) for m in random_messages[:2]]
new_messages = add_messages(random_messages, remove_message_list)
print([m.id for m in new_messages])
```

結果：

```text
['human-1', 'ai-1', 'human-2', 'ai-2']
```

### 在實際的 Graph 中移除訊息

前一節由程式直接呼叫 Reducer。

若要讓清理對話成為 Graph 流程的一部分，就需要由節點選出要刪除的訊息，並將刪除結果反映到 Graph 狀態。

責任分工：節點回傳移除清單，LangGraph 再依 `messages` 欄位的 Reducer 套用更新。

以下節點接收 `MessagesState`，然後會移除最早兩則訊息。

```python
def delete_messages_node(state: MessagesState) -> dict:
    remove_message_list = [
        RemoveMessage(id=m.id) for m in state["messages"][:2]
    ]
    return {"messages": remove_message_list}


message_builder = StateGraph(MessagesState)
message_builder.add_node("delete_messages", delete_messages_node)
message_builder.add_edge(START, "delete_messages")
message_builder.add_edge("delete_messages", END)
message_graph = message_builder.compile()

result = message_graph.invoke({"messages": random_messages})
print([m.id for m in result["messages"]])
```

上述程式:
1. 用 `state["messages"]` 讀取清單；清單內的訊息是物件，因此用 `m.id` 取得 ID。
2. 這些 ID 包成 `RemoveMessage`，放在回傳字典的 `messages` 欄位.


結果：

```text
['human-1', 'ai-1', 'human-2', 'ai-2']
```

節點保留輸入 state，回傳更新即可，無須自行呼叫 `add_messages`。

刪除訊息時，要注意 tool call 與 tool message 的配對關係, 避免刪除訊息後造成無法配對而產生錯誤, 參考：[Delete messages](https://docs.langchain.com/oss/python/langgraph/add-memory#delete-messages)。

## 參考資料

- 課程 notebook：`ai_agent_course/notebooks/lg-state-schema/reducer.ipynb`。
- [LangGraph Graph API：Reducers](https://docs.langchain.com/oss/python/langgraph/graph-api#reducers)
- [LangGraph：INVALID_CONCURRENT_GRAPH_UPDATE](https://docs.langchain.com/oss/python/langgraph/errors/INVALID_CONCURRENT_GRAPH_UPDATE)
- [Python：Annotated](https://docs.python.org/3/library/typing.html#typing.Annotated)
- [LangGraph：MessagesState](https://docs.langchain.com/oss/python/langgraph/graph-api#messagesstate)
- [LangGraph：add_messages API](https://reference.langchain.com/python/langgraph/graph/message/add_messages)
- [LangGraph：Delete messages](https://docs.langchain.com/oss/python/langgraph/add-memory#delete-messages)

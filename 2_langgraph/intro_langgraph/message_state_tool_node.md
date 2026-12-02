# MessagesState 與 ToolNode：建立可呼叫工具的 Graph

## 學習目標

完成本章後，你應能：

- 使用 `MessagesState` 保存使用者、模型及工具的訊息。
- 說明 `add_messages` 如何合併節點回傳的訊息。
- 在 Node 中呼叫綁定工具的 Chat Model，取得 `AIMessage`。
- 使用 `ToolNode` 執行工具呼叫，取得 `ToolMessage`。
- 依據 `tool_calls` 設定 Conditional Edge，完成模型與工具之間的循環。

## 簡介

本章延續前章 [Simple Graph](simple_graph.md) 的 State、Node 與 Edge 概念，加入 **訊息列表(messages)** 與 **工具呼叫(tool calls)** 的概念，建立一個可呼叫工具的 Graph (Agent)。



## 1. 處理對話訊息(messages)

上一章的 State 保存一個字串，每個 Node 讀取字串後回傳更新。

本章的 State 改為保存一串訊息(或者「歷史對話」)，讓模型能看到使用者的問題，也能看到工具執行後的結果。


### 要建立的 Agent 功能

使用者提出問題：

> 請問 2026-09-09 所在月份的最後一天是幾月幾日、星期幾？

Agent 先呼叫模型，該模型有綁定工具，以便產生工具呼叫(tool calls).

模型提出工具呼叫後，由工具計算月底日期與星期，再將結果交給模型組織回答。

本例的日期由使用者提供。

函數`get_last_day_weekday` 負責計算指定日期所在月份的月底，沒有讀取系統今天日期的功能。

```mermaid
graph LR
    S([START]) --> M["model_node<br/>呼叫綁定工具的模型"]
    subgraph "Tool Execution Loop"
        M -->|有 tool_calls| T["tools_node<br/>執行工具"]
        T -->|回傳 ToolMessage| M
    end
    M -->|沒有 tool_calls| E([END])
```

Agent 執行的兩種預期路徑：

```text
需要日期計算：START → model_node → tools_node → model_node → END
一般問候：    START → model_node → END
```

模型決定是否提出工具呼叫；路由函式讀取這個決定，選擇下一個節點。工具完成後，固定回到模型節點，讓模型根據結果回答。

## 2. 用 Messages 表示互動內容

Agent 的狀態是一個訊息列表，包含使用者、模型與工具的訊息。
這個訊息列表描述了整個對話的歷史，模型可以依據這些訊息決定下一步。

| 訊息型別 | 本例由誰提供 | 用途 |
|---|---|---|
| `SystemMessage` | 開發者 | 提供模型的任務與回覆規則 |
| `HumanMessage` | 應用程式根據使用者輸入建立 | 保存問題 |
| `AIMessage` | Chat Model 回傳 | 保存模型回答，也可能包含工具呼叫 |
| `ToolMessage` | 工具執行元件建立 | 保存工具執行結果，供模型接續處理 |

先建立 Agent 所需的初始狀態：

```python
from langchain_core.messages import HumanMessage, SystemMessage

input_messages = [
    SystemMessage(content="請以繁體中文回答使用者。"),
    HumanMessage(content="2026-09-09 所在月份的最後一天是星期幾？"),
]
```

來源：[LangChain Messages](https://docs.langchain.com/oss/python/langchain/messages)。

## 3. 定義 Graph State

LangGraph 使用 Graph 描述 Agent 的工作流程，Graph 的 State 保存 Agent 的狀態。

Graph State schema 描述了狀態中有哪些欄位，以及每個欄位的型別與更新方式。

訊息列表(messages)是 Graph State 的一個的基本欄位。


### 使用內建的 MessagesState

`MessagesState` 是 LangGraph 提供的 State schema。它定義 `messages` 欄位，並為這個欄位配置 `add_messages` reducer。

```python
from langgraph.graph import MessagesState

class State(MessagesState):
    pass
```

`State` 繼承後即可使用 `messages`。本例沒有增加其他欄位，也可以直接使用 `StateGraph(MessagesState)` 建構 Graph。

初始狀態是一般字典：

```python
initial_state = {"messages": input_messages}
```

請注意 API 名稱是複數的 **`MessagesState`**。

### 使用 Reducer 更新 messages

Reducer 負責合併新值至現有欄位。

`MessagesState` 的 `messages` 欄位配置了 `add_messages` reducer，讓節點回傳的訊息列表能與現有訊息合併。

`add_messages` 的兩個主要輸入為：

- `left`：目前已保存的訊息。
- `right`：這次新增或更新的訊息。

以下先用函式直接觀察合併結果：

```python
from langchain_core.messages import AIMessage, HumanMessage
from langgraph.graph.message import add_messages

messages = [
    HumanMessage(content="Hello", id="user-1"),
    AIMessage(content="Hi", id="ai-1"),
]
new_messages = [HumanMessage(content="今天是星期幾？", id="user-2")]

updated_messages = add_messages(messages, new_messages)
print([message.content for message in updated_messages])
# 預期：['Hello', 'Hi', '今天是星期幾？']
```

當新訊息的 `id` 與既有訊息相同，`add_messages` 會以新訊息取代該位置的舊訊息：

```python
replacement = [AIMessage(content="你好！", id="ai-1")]
updated_messages = add_messages(updated_messages, replacement)
print([message.content for message in updated_messages])
# 預期：['Hello', '你好！', '今天是星期幾？']
```

所以，`add_messages` 同時支援新增訊息及依 ID 更新訊息。

![add_messages 合併目前的 messages 與本次更新：新 ID 加到列表末尾，相同 ID 在原位置取代。](img/add-messages-reducer.png)

在 Graph 中，節點只要回傳本次更新：

```python
# 節點內的回傳形式；result 是本次模型產生的 AIMessage。
return {"messages": [result]}
```

LangGraph 就會呼叫 `messages` 欄位的 reducer，將 `[result]` 合併進目前的訊息列表。
若 `messages` 沒有配置 reducer，新回傳的列表會覆蓋整個舊列表。

來源：[Graph API：State 與 reducer](https://docs.langchain.com/oss/python/langgraph/graph-api)、[add_messages API](https://reference.langchain.com/python/langgraph/graph/message)。

### 手動建立配置 reducer 的 State schema 欄位

若要看清楚 schema 與 reducer 的關係，可以用以下寫法取代繼承方式：

```python
from typing import Annotated
from typing_extensions import TypedDict
from langchain_core.messages import AnyMessage
from langgraph.graph.message import add_messages

class CustomState(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]
```

- `Annotated` 將 `add_messages` 附加在欄位型別上，供 LangGraph 決定更新方式。
- `list[AnyMessage]` 中的 `AnyMessage` 表示可接受的訊息型別


## 4. 定義日期計算工具

State 準備好後，接著建立實際執行日期計算的函式。

本工具接收日期字串及其格式，回傳兩個字串：月底日期、中文星期名稱。


### 將函式轉為 Tool

`@tool` 將函式轉為 LangChain Tool。函式名稱、參數型別及 docstring 提供工具規格，讓模型知道何時使用，以及要傳入哪些參數。

```python
import calendar
from datetime import datetime
from langchain_core.tools import tool

@tool
def get_last_day_weekday(
    date_str: str,
    date_format: str = "%Y-%m-%d",
) -> tuple[str, str]:
    """計算指定日期所在月份的最後一天及中文星期名稱。

    Args:
        date_str: 日期字串，例如 2026-09-09。
        date_format: 日期解析格式，預設為 %Y-%m-%d。

    Returns:
        月底日期的 ISO 字串，以及中文星期名稱。
    """
	# 1. 將字串解析為 datetime 物件
    dt = datetime.strptime(date_str, date_format)
    # 2. 取得該月的最後一天; calendar.monthrange() 回傳 (該月第一天的星期, 該月天數)
    _, last_day = calendar.monthrange(dt.year, dt.month)
    # 3. 取得月底日期
    last_date = dt.replace(day=last_day).date()
    # 4. 定義中文星期名稱
    weekdays_zh = [
        "星期一", "星期二", "星期三", "星期四",
        "星期五", "星期六", "星期日",
    ]
    return last_date.isoformat(), weekdays_zh[last_date.weekday()]
```

計算步驟：

1. `strptime()` 將字串解析為日期時間物件。
2. `calendar.monthrange()` 回傳該月第一天的星期及該月天數；本例只使用天數。
3. `replace(day=last_day)` 取得月底日期。
4. `weekday()` 回傳星期編號，星期一為 `0`，星期日為 `6`。

先直接呼叫工具，檢查日期計算，不需要使用模型：

```python
print(get_last_day_weekday.invoke({"date_str": "2026-09-09"}))
# 預期：('2026-09-30', '星期三')

print(get_last_day_weekday.invoke({"date_str": "2024-02-01"}))
# 預期：('2024-02-29', '星期四')
```

此處 `.invoke()` 接收工具參數字典，回傳函式結果。稍後透過 Graph 執行時，`ToolNode` 會將結果包裝成訊息。

來源：[LangChain Tools](https://docs.langchain.com/oss/python/langchain/tools)、Python [calendar](https://docs.python.org/3/library/calendar.html) 與 [datetime](https://docs.python.org/3/library/datetime.html)。

## 5. 讓模型產生工具呼叫(Tool Calls)

我們必須提供工具清單給模型，模型才能產生工具呼叫(tool calls)。

### Binding Tools：提供可使用的工具規格

使用 `bind_tools()` 將工具規格提供給模型。它回傳實作 `Runnable` 的模型物件，可使用 `.invoke()` 呼叫。

```python
from langchain_openai import ChatOpenAI

tools = [get_last_day_weekday]
llm = ChatOpenAI(model="gpt-5-nano")
llm_with_tools = llm.bind_tools(tools)
```

`tools` 是列表，即使只有一個工具，也使用 `[get_last_day_weekday]`。

`bind_tools()` 提供模型選擇工具的能力，以產生工具呼叫(tool calls). 

工具呼叫列出模型選擇的工具名稱、參數字典及呼叫 ID，但不會執行工具。

工具函要在 Tool Node 執行階段才被執行。


### AIMessage 中的 tool_calls

模型回傳的 `AIMessage` 可能包含如下的 `tool_calls`。以下為結構示意，ID 為教學用名稱：

```json
[
  {
    "name": "get_last_day_weekday",
    "args": {"date_str": "2026-09-09"},
    "id": "call_example_1",
    "type": "tool_call"
  }
]
```

| 欄位 | 內容來源與用途 |
|---|---|
| `name` | 模型從提供的工具規格選出的工具名稱 |
| `args` | 模型依問題產生的參數字典，供工具執行時使用 |
| `id` | 模型 API 回應中的呼叫識別碼，供結果訊息對應原呼叫 |
| `type` | LangChain 標準化工具呼叫結構的型別標記 |

實際讀取方式為 `result.tool_calls`，它是一個列表。沒有提出工具呼叫時，通常是空列表 `[]`。

### 建立呼叫模型的節點函數(Node Function)

模型節點函數(model_node function)接收目前 State，將訊息列表送入模型，最後回傳這次產生的 `AIMessage`。

```python
from langgraph.graph import MessagesState

class State(MessagesState):
    pass


def model_node(state: State) -> dict:
    result = llm_with_tools.invoke(state["messages"])
    return {"messages": [result]}
```

模型的輸入是 `state["messages"]`；節點的回傳值則是狀態更新字典。

來源：[Models：Tool calling](https://docs.langchain.com/oss/python/langchain/models#tool-calling)、[ChatOpenAI integration](https://docs.langchain.com/oss/python/integrations/chat/openai)。

## 6. 使用 ToolNode 執行工具

模型節點已能提出工具呼叫，接著需要一個節點實際執行函式，此節點稱為 **工具節點(Tool Node)**。

`ToolNode` 是 LangGraph 預建的工具執行節點，由 `langgraph.prebuilt` 匯入，接收工具清單，並依 `tool_calls` 執行對應的工具。

```python
from langgraph.prebuilt import ToolNode

tools = [get_last_day_weekday]
tools_node = ToolNode(tools)
```

ToolNode 內可以有多個工具，從 `State` 中的工具呼叫, 依 `name` 找到工具，再以工具呼叫中的 `args` 執行。

ToolNode 會將執行結果會被包裝為 `ToolMessage`，並以 `{"messages": [...]}` 回傳，由 Graph 的 reducer 合併。

`ToolNode` 也支援多個工具呼叫的平行執行。


### ToolMessage 如何對應原來的工具呼叫(ToolCall)

ToolNode 回傳 ToolMessage 後，如何知道這則結果回應哪一次工具呼叫呢？

模型(有支援 Tool Call 的 LLM 模型)使用 `ToolMessage.tool_call_id` 來對應原來的工具呼叫 `ToolCall.id`，以便模型知道這則結果回應哪一次工具呼叫。

先前的 `AIMessage.tool_calls[0]` 的 `id` 為 `call_example_1`. 
ToolNode 執行後，回傳的 `ToolMessage.tool_call_id` 也會是 `call_example_1`。

```text
AIMessage.tool_calls[0].id  = "call_example_1"
                  |
                  | 執行 get_last_day_weekday
                  ↓
ToolMessage.tool_call_id   = "call_example_1"
ToolMessage.content        = 月底日期與星期的序列化結果
```


來源：[ToolNode API](https://reference.langchain.com/python/langgraph.prebuilt/tool_node/ToolNode)、[Messages：Tool message](https://docs.langchain.com/oss/python/langchain/messages#tool-message)。

## 7. 定義 edge function

### 依最新 AIMessage 決定下一步

路由函式安排在 `model_node` (`node_1`) 之後執行. 

路由函式要依 Messages 中的最後一則訊息，決定下一個節點:
- 若是 `AIMessage` 含有 `tool_calls`，表示模型提出了工具呼叫，路由前往 `tools_node`。
- 否則，路由前往 `END`，回覆使用者。

路由函式的輸入是目前的 State，回傳下一個節點名稱或 `END`:

```python
def decide_next_node(state: State) -> Literal["tools_node", "end_node"]:
    """
    Decide the next node based on the last AI message in the state.
    If the last AI message has tool calls, go to the tools_node.
    Otherwise, go to the end_node.
    """
    # get the last AIMessage from the messages list
    last_ai_message = next(
        (msg for msg in reversed(state["messages"]) if isinstance(msg, AIMessage)), 
        None)    

    if last_ai_message and last_ai_message.tool_calls:
        return "tools_node"
    else:
        return "end_node"
```

函式回傳路由標籤。`"tools_node"` 表示執行工具，`"end_node"` 表示結束。

可在加入 `conditional_edges()` 時, 提供 `path_map` 將路由標籤對應到節點名稱或 `END` 結點。

### 使用內建的 `tools_condition`


上述的路由函式經常被使用，因此 LangGraph 提供[內建的 `tools_condition`](https://reference.langchain.com/python/langgraph.prebuilt/tool_node/tools_condition) 供開發者使用。

`tools_condition` 是一個 utility function，實作了 ReAct-style agents 的標準條件邏輯：
- 如果最後的 `AIMessage` 包含工具呼叫，則回傳 `tools` 標籤，表示要路由到工具執行節點。
- 否則，回傳 `__end__` 標籤，表示結束工作流程。

所以，`decide_next_node()` 可直接替換為 `tools_condition`，並在 `conditional_edges()` 中使用 `path_map` 將標籤對應到節點名稱或 `END`。

程式如下:
```python
from langgraph.graph import StateGraph, END
from langgraph.prebuilt.tool_node import tools_condition

builder = StateGraph(State)
...
builder.add_conditional_edges(
    "model_node",
    tools_condition,
    # 手動指定路由標籤對應的節點名稱或 END
    path_map={"tools": "tools_node", "__end__": END},
)       
```


## 8. 建構 Graph

### 註冊 Node 與 Edge

接著使用前面定義的 `State`、`model_node`(node_1)、`tools_node`(node_2) 及路由函式建構 Graph。

```python
from langgraph.graph import START, END, StateGraph

# 建立 Graph builder
builder = StateGraph(State)

# 註冊節點
builder.add_node("model_node", model_node)
builder.add_node("tools_node", tools_node)

# 註冊 normal edge 與 conditional edge
builder.add_edge(START, "model_node")
builder.add_conditional_edges(
    "model_node",
    decide_next_node,
    path_map={"tools_node": "tools_node", "end_node": END},
)
builder.add_edge("tools_node", "model_node")

# 編譯 Graph
graph = builder.compile()
```

`path_map` 將路由標籤對應到節點名稱或 `END`。

`"end_node"` 是路由標籤，對應 LangGraph 內建的終點 `END`。

`tools_node → model_node` 讓模型收到工具結果後，再產生回答或下一次工具呼叫。如果直接將工具節點接到 `END`，流程會停在工具結果，缺少模型整理答案的步驟。

編譯後可取得 Mermaid 圖形文字：

```python
print(graph.get_graph().draw_mermaid())
```

![](img/26-Sep-10-11-21-28.png)

來源：[Graph API：Conditional edges 與 compilation](https://docs.langchain.com/oss/python/langgraph/graph-api)。

### 建立 Graph 的程式設計模式

![建立工具呼叫 Graph 的四個步驟。準備 State、節點與路由，建立 builder 並註冊節點，接上固定邊與條件邊，最後編譯並執行。](img/tool-graph-programming-pattern.png)

## 9. 執行 Graph 並觀察訊息

### 傳入初始狀態

Graph 的 State schema 有 `messages` 欄位，因此 `graph.invoke()` 接收包含此欄位的字典。

System Message 說明何時使用日期工具，以及收到結果後如何回答：

```python
from langchain_core.messages import HumanMessage, SystemMessage

system_message = SystemMessage(content=(
    "你是日期查詢助理，請以繁體中文回答。"
    "使用者提供日期並詢問該月最後一天或星期時，"
    "請使用 get_last_day_weekday 工具計算。"
    "取得工具結果後，依據結果回答。"
    "若缺少計算所需的日期，請先詢問使用者。"
    "一般問候直接回覆。"
))

result = graph.invoke({
    "messages": [
        system_message,
        HumanMessage(content="2026-09-09 所在月份的最後一天是幾月幾日、星期幾？"),
    ]
})

for message in result["messages"]:
    message.pretty_print()
```

在一次工具呼叫後就完成回答的情況，訊息累積順序如下：

| 階段 | 本次加入的訊息 | 功能 |
|---|---|---|
| 初始輸入 | `SystemMessage`、`HumanMessage` | 提供規則與問題 |
| 第一次模型節點 | 帶有 `tool_calls` 的 `AIMessage` | 要求日期計算 |
| 工具節點 | `ToolMessage` | 提供 `2026-09-30` 與星期三 |
| 第二次模型節點 | 沒有 `tool_calls` 的 `AIMessage` | 整理答案，接著結束 |

預期答案的內容為：

> 2026 年 9 月的最後一天是 2026-09-30，星期三。

這是依日期計算得到的預期內容。

此 Graph 沒有另訂工具次數上限，持續循環而超過 LangGraph 的執行步數限制時會拋出錯誤。

### 直接回答的路徑

用一般問候作為新的輸入：

```python
result = graph.invoke({
    "messages": [
        system_message,
        HumanMessage(content="你好！"),
    ]
})
print(result["messages"][-1].content)
```

若模型未提出工具呼叫，路由直接前往 `END`。

### 延續上一輪對話

此 Graph 未設定跨次呼叫的狀態保存機制(short-term memory)。

若要延續對話，可將上一輪回傳的訊息與新問題合併成新的 messages，再呼叫 Graph。

```python
continued_messages = result["messages"] + [
    HumanMessage(content="那 2024-02-01 所在月份的最後一天呢？")
]
result = graph.invoke({"messages": continued_messages})
print(result["messages"][-1].content)
```


## 10. ToolNode 與 Agent with tools 的關係

本章實作了 ReAct Agent 的核心概念：模型節點提出工具呼叫 → 工具節點執行 → 回到模型節點解釋結果

```mermaid
graph LR
    S([START]) --> M["模型節點<br/>Reason：分析問題並決定下一步"]
    M -->|有 tool_calls| T["工具節點<br/>Act：執行工具"]
    T --> O[("ToolMessage<br/>Observation：工具結果")]
    O --> M
    M -->|沒有 tool_calls| E([END])
```

LangChain 提供 `create_agent()`，可直接建立 ReAct Agent, 將工具列表傳給它. 
LangChain 的 Agent 會在內部會建立類似的循環, 不需要使用者自己定義 Node 與 Edge。

以下列出幾種情境，說明何時使用 `create_agent()`，何時使用自建的 `ToolNode`。

| 需求 | 優先考慮的做法 | 理由 |
|---|---|---|
| 模型選工具、讀結果、繼續判斷或回答 | `create_agent` | 符合標準 ReAct 迴圈。 |
| 工具呼叫需要人工核准、修改或拒絕 | `create_agent` 搭配 HITL middleware | 官方已提供工具呼叫審查機制。 |
| Node A 執行工具，Node B 檢核結果 | 自建 graph，配置 `ToolNode` | 需要明確指定工具結果的下一個處理節點。 例如: 工具執行後必須先通過獨立業務檢核 |



## 參考資料


1. LangChain，[Graph API overview](https://docs.langchain.com/oss/python/langgraph/graph-api)：State、MessagesState、reducer、Node、Edge 與編譯。
2. LangChain，[Messages](https://docs.langchain.com/oss/python/langchain/messages)：訊息角色與工具呼叫的對應關係。
3. LangChain，[add_messages 所在的 message 模組](https://reference.langchain.com/python/langgraph/graph/message)：訊息合併與依 ID 更新。
4. LangChain，[Tools](https://docs.langchain.com/oss/python/langchain/tools)：工具定義與參數規格。
5. LangChain，[Models](https://docs.langchain.com/oss/python/langchain/models)：工具綁定、工具呼叫與執行循環。
6. LangChain，[ToolNode API](https://reference.langchain.com/python/langgraph.prebuilt/tool_node/ToolNode)：匯入位置、輸入輸出及工具執行。
7. LangChain，[ChatOpenAI integration](https://docs.langchain.com/oss/python/integrations/chat/openai)：套件、API Key 與模型初始化。
8. LangChain，[Agents](https://docs.langchain.com/oss/python/langchain/agents)：`create_agent` 與 Agent 循環。
9. Python，[calendar](https://docs.python.org/3/library/calendar.html) 與 [datetime](https://docs.python.org/3/library/datetime.html)：月底天數與星期計算。


## 附錄

### 找出最近的 AIMessage 的程式技巧

典型找出最新 AIMessage 的寫法如下：

```python
last_ai_message = state["messages"][-1]
```

但這個寫法假設最後一則訊息一定是 `AIMessage`，若最後一則訊息是 `HumanMessage` 或 `ToolMessage`，就會出錯。

比較安全的寫法是使用 generator expression 與 `next()`，從訊息串列尾端往前找，直到找到第一個 `AIMessage`：

```python
last_ai_message = next(
        (msg for msg in reversed(state["messages"]) if isinstance(msg, AIMessage)), 
        None) 
```

這段寫法用來找出訊息串列中**最新的一則 `AIMessage`**：

- `state["messages"]`：取得 State 內的訊息串列。
- `reversed(...)`：由串列尾端往前走，因此會先檢查最新訊息。
- `(msg for msg in ... if isinstance(msg, AIMessage))`：這是 generator expression，只產生型別為 `AIMessage` 的訊息，略過 `HumanMessage`、`ToolMessage` 等其他訊息。
- `next(..., None)`：取第一個符合條件的訊息；若完全沒有 `AIMessage`，則回傳預設值 `None`，避免拋出 `StopIteration`。

等同於從最新訊息開始逐一尋找，找到第一個 `AIMessage` 就停止，不需要掃描整個串列。

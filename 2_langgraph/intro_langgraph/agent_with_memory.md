# Agent with Memory：讓 Agent 延續多輪對話

延續[上一章的日期查詢 Agent](message_state_tool_node.md)，本章加入短期記憶，讓 Agent 能根據前一輪的日期回答追問。

## 學習目標

- 說明 `MessagesState`、checkpointer 與 `thread_id` 的分工。
- 使用 `InMemorySaver` 保存同一段對話的 State。
- 透過多輪呼叫與訊息紀錄，觀察 Agent 如何使用先前的工具結果。

## 1. 為什麼需要記憶？

先前的 Agent 能計算指定月份的最後一天。本章再加入「取得今天日期」與「查詢星期」兩個工具，完成以下對話。

以下以 **2026-09-11** 為示意日期；實際日期依執行環境而定。

```text
User：今天是幾月幾號？
Agent：今天是 2026 年 9 月 11 日。
User：那是星期幾？
Agent：星期五。
User：當月的最後一天是幾號？星期幾？
Agent：2026 年 9 月 30 日，星期三。
```

第二輪的「那」與第三輪的「當月」都需要前文才能確定日期。若每次只把新問題交給模型，模型就會缺少這些資訊。

本章讓 Graph 保存對話 State，並在下一輪恢復訊息紀錄，再交給模型判斷。

## 2. 記憶如何運作？

本章使用的**短期記憶**是同一個 Thread 內的對話狀態。Thread 代表一段獨立對話，由 `thread_id` 識別。[1][2]

| 元件 | 責任 |
|---|---|
| `MessagesState` | 保存 `messages`；透過 `add_messages` 合併新訊息，相同 ID 的訊息會被更新 |
| Checkpoint | Graph 執行過程中的 State 快照 |
| Checkpointer | 儲存與讀取 Checkpoint，供 Graph 恢復 State |
| `thread_id` | 指定本次呼叫屬於哪一段對話 |

同一個 Thread 的下一輪呼叫，處理流程如下：

```text
指定 thread_id → 讀取已保存的 State → 合併本輪新訊息
             → 執行模型與工具節點 → 保存更新後的 State
```

Checkpointer 的運作由 LangGraph API Server 管理，使用者無需介入。

## 3. 建立日期工具與 Graph


### 3.1 日期工具

保留原有的月底計算工具，再加入兩個工具：

| 工具 | 輸入 | 回傳值 |
|---|---|---|
| `get_today_date` | 無 | 執行環境的今天日期 |
| `get_weekday_name` | 指定日期 | 中文星期名稱 |

日期統一使用 `YYYY-MM-DD`。

`date.today()` 依執行環境的本地日期取值(伺服器的時區設定會影響結果)。

所以，目前共有三個工具函數: get_last_day_weekday、get_today_date、get_weekday_name。

```python
import calendar
from datetime import date
from langchain_core.tools import tool

WEEKDAYS_ZH = ["星期一", "星期二", "星期三", "星期四", "星期五", "星期六", "星期日"]


@tool
def get_last_day_weekday(date_str: str) -> tuple[str, str]:
    """輸入 YYYY-MM-DD 日期，回傳該月最後一天的日期與中文星期。"""
    dt = date.fromisoformat(date_str)
    last_day = calendar.monthrange(dt.year, dt.month)[1]
    last_date = dt.replace(day=last_day)
    return last_date.isoformat(), WEEKDAYS_ZH[last_date.weekday()]


@tool
def get_today_date() -> str:
    """回傳執行環境的今天日期，格式為 YYYY-MM-DD。"""
    return date.today().isoformat()


@tool
def get_weekday_name(date_str: str) -> str:
    """輸入 YYYY-MM-DD 日期，回傳中文星期名稱。"""
    dt = date.fromisoformat(date_str)
    return WEEKDAYS_ZH[dt.weekday()]

# 建立工具清單
tools = [get_last_day_weekday, get_today_date, get_weekday_name]
```

### 3.2 模型與工具節點

沿用前章的流程：模型提出工具呼叫，`ToolNode` 執行工具並回傳 `ToolMessage`，再由模型組織回答。模型與 `ToolNode` 必須使用同一份工具清單。

```python
from langchain_openai import ChatOpenAI
from langgraph.graph import START, END, StateGraph, MessagesState
from langgraph.prebuilt import ToolNode, tools_condition

llm = ChatOpenAI(model="gpt-5-nano")
llm_with_tools = llm.bind_tools(tools)


def model_node(state: MessagesState):
    response = llm_with_tools.invoke(state["messages"])
    return {"messages": [response]}


builder = StateGraph(MessagesState)
builder.add_node("model_node", model_node)
builder.add_node("tools_node", ToolNode(tools))
builder.add_edge(START, "model_node")
builder.add_conditional_edges(
    "model_node",
    tools_condition,
    {"tools": "tools_node", "__end__": END},
)
builder.add_edge("tools_node", "model_node")
```


## 4. 為 Graph 加入 Checkpointer

直接在 Python 或 Notebook 執行 Graph 時，將 checkpointer 傳入 `compile()`：[1]

```python
from langgraph.checkpoint.memory import InMemorySaver

memory_saver = InMemorySaver()
react_agent_with_memory = builder.compile(checkpointer=memory_saver)
```

`InMemorySaver` 將資料保存在目前 Python 程序的記憶體中，適合練習。

### 使用 Agent Server 時

若透過 `langgraph dev` 啟動 Agent (LangGraph API) Server，則不需要在 `compile()` 傳入 checkpointer。Server 會自動建立 checkpointer. 

```python
react_agent_with_memory = builder.compile()
```

## 5. 執行三輪對話

以下回到 **Python／Notebook 搭配 `InMemorySaver`** 的執行方式。

### 第一輪：取得今天日期

在 `config` 中設定 `thread_id`。第一輪傳入任務指示與使用者問題。

```python
config = {"configurable": {"thread_id": "t_001"}}

r1 = react_agent_with_memory.invoke(
    {"messages": [
        {"role": "system", "content": (
            "你是日期查詢助理，請用繁體中文回答。"
            "今天日期、星期與月底日期請使用工具查詢。"
        )},
        {"role": "user", "content": "今天是幾月幾號？"},
    ]},
    config=config,
)
r1["messages"][-1].pretty_print()
```

### 第二輪：沿用先前日期

使用相同的 `config`，只傳入本輪新問題。Graph 會恢復先前的 State，因此不必重新傳送整份歷史紀錄。

```python
r2 = react_agent_with_memory.invoke(
    {"messages": [{"role": "user", "content": "那是星期幾？"}]},
    config=config,
)
r2["messages"][-1].pretty_print()
```

### 第三輪：查詢月底

繼續使用同一個 Thread，讓 Agent 根據前文確定月份。

```python
r3 = react_agent_with_memory.invoke(
    {"messages": [{"role": "user", "content": "當月的最後一天是幾號？星期幾？"}]},
    config=config,
)
r3["messages"][-1].pretty_print()
```

以 `2026-09-11` 為例，三輪預期分別回答今天日期、星期五，以及 `2026-09-30`、星期三。

實際回覆措辭與工具呼叫次數可能不同。

## 6. 從訊息紀錄觀察記憶

印出第三輪完成後的全部訊息：

```python
for message in r3["messages"]:
    message.pretty_print()
```

原稿的訊息紀錄可精簡為以下流程；省略 System Message 與工具呼叫 ID：

```text
================================ System Message ================================

你是日期查詢助理，請用繁體中文回答。今天日期、星期與月底日期請使用工具查詢。
================================ Human Message =================================

今天是幾月幾號？
================================== Ai Message ==================================
Tool Calls:
  get_today_date (call_7fdsozf5VmkILJfawMXFBsPx)
 Call ID: call_7fdsozf5VmkILJfawMXFBsPx
  Args:
================================= Tool Message =================================
Name: get_today_date

2026-12-06
================================== Ai Message ==================================
Tool Calls:
  get_weekday_name (call_bmZHe1kdHyNMwom6d74h8ro5)
 Call ID: call_bmZHe1kdHyNMwom6d74h8ro5
  Args:
    date_str: 2026-12-06
  get_last_day_weekday (call_aL6s8y5hK0aITSNTgAQKBrve)
 Call ID: call_aL6s8y5hK0aITSNTgAQKBrve
  Args:
    date_str: 2026-12-06
================================= Tool Message =================================
Name: get_weekday_name

星期日
================================= Tool Message =================================
Name: get_last_day_weekday

["2026-12-31", "星期四"]
================================== Ai Message ==================================

今天是 2026 年 12 月 6 日，星期日。
本月月底日期為 2026 年 12 月 31 日，星期四。
================================ Human Message =================================

那是星期幾？
================================== Ai Message ==================================

你指的是哪個日期呢？根據前面的資訊：

- 今天是 2026-12-06，星期日。
- 本月月底是 2026-12-31，星期四。

如果你想查其他日期的星期幾，告訴我日期即可。
================================ Human Message =================================

當月的最後一天是幾號？星期幾？
================================== Ai Message ==================================

當月的最後一天是 2026 年 12 月 31 日，星期四。
```

觀察第二輪：使用者沒有提供日期，模型卻在工具參數中填入 `2026-09-11`。
這個日期來自第一輪保留的訊息。記憶包含使用者問題、模型回答與工具結果，讓後續模型呼叫取得完整脈絡。

觀察第一輸， AIMessage -> ToolMessage 的循環有兩次。


![日期助理的三輪對話時序圖。第一輪先查日期，再由同一則 AIMessage 提出兩個工具呼叫，ToolNode 各回傳一則工具訊息。第二、三輪根據前文回答。](img/agent-memory-tool-call-sequence.png)

### 練習：改用另一個 Thread

保持原本的 Graph，使用新的 `thread_id` 提問：

```python
new_config = {"configurable": {"thread_id": "t_002"}}
r_new = react_agent_with_memory.invoke(
    {"messages": [{"role": "user", "content": "剛才查到的日期是幾號？"}]},
    config=new_config,
)
for message in r_new["messages"]:
    message.pretty_print()
```

檢查訊息列表：`t_002` 不會載入 `t_001` 的歷史, 因為對話緒的 checkpoints 是相互獨立的。

## 參考資料

1. [LangGraph：Memory](https://docs.langchain.com/oss/python/langgraph/add-memory) — 短期記憶、`InMemorySaver` 與資料庫 checkpointer。
2. [LangGraph：Persistence](https://docs.langchain.com/oss/python/langgraph/persistence) — Thread、Checkpoint 與 Agent Server 的狀態保存。
3. [LangChain：ChatOpenAI integration](https://docs.langchain.com/oss/python/integrations/chat/openai) — 模型初始化與工具綁定。
4. [LangSmith：Data storage and privacy](https://docs.langchain.com/langsmith/data-storage-and-privacy) — `langgraph dev` 的本地資料儲存。

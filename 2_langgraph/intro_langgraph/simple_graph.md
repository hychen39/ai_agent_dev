
# 一個簡單的 Graph

## 學習目標


- Graph 建構過程
- Node 與 Edge 的程式碼的撰寫
- 更新 Graph 狀態
- 執行 Graph 並取得最終狀態

## Simple Graph

要實作的 Graph 範例:

![](../intro_langgraph/img/langgraph-simple-graph.png)

註記:
> 本章依據 LangChain Academy 的 `module-1/simple-graph.ipynb`，將上圖實作成可以執行的 Python 程式。
> 範例不需要呼叫 LLM，也不需要模型 API Key。

本章的 Demo ipynb: [simple-graph.ipynb]($code_repo/notebooks/lg-intro_langgraph/simple-graph.ipynb)

## Graph 的流程

這個 Graph 接收一句自我介紹，如 `"Hi, this is Lance."`。

之後 `node_1` 補且 `I am`，再隨機選擇執行 `node_2` 或 `node_3`，補上 ` happy!` 或 ` sad!`。

可能的路徑:

```text
START → node_1 → node_2 → END
START → node_1 → node_3 → END
```


## Graph 結構分析

State:
- Graph 的 State 為一字串，儲存目前的句子。
- 每個節點都可以讀取及更新目前的句子(目前 Graph State)

Nodes:
- Start: 入口節點，接收初始輸入。
- node_1: 讀取句子，補上 ` I am`，回傳更新後的狀態(句子)。
- node_2: 讀取句子，補上 ` happy!`，回傳更新後的狀態(句子)。
- node_3: 讀取句子，補上 ` sad!`，回傳更新後的狀態(句子)。
- End: 結束節點，回傳最終狀態。

Edges:
- Normal Edge: 連接 `START` → `node_1`，以及 `node_2` → `END` 與 `node_3` → `END`。
- Conditional Edge: 連接 `node_1` → `node_2` 及 `node_1` → `node_3`，由**路由函式**決定下一個節點。

路由函數(Route function):
- Conditional Edge 需要一個路由函式，依照目前的狀態決定下一個節點。

![](img/langgraph-simple-graph-implement.png)

## 定義 State、Node 與 Edge

### 3. 定義 State：流程要保存哪些資料？

流程中的節點需要讀取目前的句子。
需要定義 State 的結構，此結構稱為 **State schema**，

用 `TypedDict` 描述狀態字典的欄位名稱與預期型別。

```python
from typing_extensions import TypedDict

class State(TypedDict):
    # 保存目前的句子
    graph_state: str
```

這段程式定義一個名稱為 `State` 的 class 做為 schema，其中只有一個欄位 `graph_state` ，其型別為 `str`。


補充說明: 
- 使用 `TypedDict` 的好處是可以在程式碼中提供靜態型別提示及檢查。在執行時期（Runtime）它依然是普通的標準字典 dict，不會進行自動的資料驗證
- 使用時，state 物件是一般 Python 字典
- 除了 `state["graph_state"]` 取得目前的句子，也可以使用 `state.get("graph_state", "default_value")` 取得目前的句子。




### 撰寫 Node：讀取狀態並回傳更新

有了 State，接著撰寫處理句子的節點。

每個節點都是 Python 函式，接收目前狀態，產生新的句子，再以**字典回傳要更新的欄位**。

> 如果 State schema 有多個欄位，節點可以只回傳需要更新的欄位；沒有回傳的欄位保持原值。

```python
def node_1(state: State) -> dict:
    print("---Node 1---")
    # 不要直接修改 state["graph_state"]，而是回傳要更新的欄位
    return {"graph_state": state["graph_state"] + " I am"}


def node_2(state: State) -> dict:
    print("---Node 2---")
    return {"graph_state": state["graph_state"] + " happy!"}


def node_3(state: State) -> dict:
    print("---Node 3---")
    return {"graph_state": state["graph_state"] + " sad!"}
```

以 `node_1` 為例，其處理順序如下：

1. 讀取 `state["graph_state"]`，取得 `"Hi, this is Lance."`。
2. 使用 Python 的 `+` 串接字串，得到 `"Hi, this is Lance. I am"`。
3. 回傳 `{"graph_state": "Hi, this is Lance. I am"}`，交給 LangGraph 更新狀態。

`print()` 讓我們觀察哪個節點被執行；`return` 提供狀態更新資料。只印出文字不會更新 `graph_state`。

### Conditional Edge 的路由函式

`node_1` 後是一個 Condition Edge. 

Conditional Edge 需要指定一個**路由函式**，依照目前狀態決定下一個節點。

 LangGraph 會呼叫 Condition Edge 中的路由函式, 決定下一個節點。

函式的 I/O:
- 輸入為目前的 State
- 輸出為下一個節點的名稱（字串）

所以典型的 **路由函式** 簽名為;

```python
from typing import Literal
def route_func(state: State) -> Literal["node_2",...]:
    ...
```

在本例中，使用亂數選擇分支，回傳 `"node_2"` 或 `"node_3"`。

```python
import random
from typing import Literal


def decide_mood(state: State) -> Literal["node_2", "node_3"]:
    user_input = state["graph_state"]

    if random.random() < 0.5:
        return "node_2"

    return "node_3"
```

`Literal["node_2", "node_3"]` 是回傳型別提示，列出預期回傳的兩個節點名稱，

我們保留 Notebook 中的 `user_input`，展示路由函式能讀取 State。不過，本例沒有使用它做判斷，所以句子的內容不會影響分支選擇。

可以在此函數中加入其他邏輯。例如: 用 LLM 判斷句子的情緒，來決定要前往 `node_2` 或 `node_3`。

Normal Edge 不需要路由函式，在建立 Graph 時直接指定來源與目的節點名稱即可。




## 建構 Graph

使用 [`StateGraph`類別](https://reference.langchain.com/python/langgraph/graph/state/StateGraph?_gl=1*7sukq3*_gcl_au*MTUxMzgyNzc4Mi4xNzgzNjk3MDYy*_ga*MTE0ODYzNjc0MC4xNzc0NTczMDU3*_ga_47WX3HKKY2*czE3ODg5MTk1MDUkbzk2JGcwJHQxNzg4OTE5NTA1JGo2MCRsMCRoMA..)建立 Graph。

`StateGraph` 只負責建構 Graph，是一個 builder, 不能直接執行。

建立 Graph 分成兩個階段:
1. 建立一個 Graph 建構物件
1. 將 Nodes 及 Edge 註冊到 Graph 中
2. 編譯成可執行的 Graph

之後，才可以執行 Graph. 

編譯得，我們會得到 [`CompiledStateGraph` 物件](https://reference.langchain.com/python/langgraph/graph/state/CompiledStateGraph)，該物件實作 `Runnable()` 介面，提供 `invoke()` 方法執行 Graph。

### 建立 Graph 並註冊節點

先初始化一個 `StateGraph`，初始化時，要指定 State schema。

```python
from langgraph.graph import StateGraph

builder = StateGraph(State)
```

接著，使用 `stateGraph.add_node("node_name", node_function)` 註冊節點名稱及相對應的 Python 函式。這些函式就是前面定義的 `node_1`、`node_2`、`node_3`。

```python
from langgraph.graph import StateGraph, START, END


builder = StateGraph(State)

builder.add_node("node_1", node_1)
builder.add_node("node_2", node_2)
builder.add_node("node_3", node_3)
```

Start 與 End 節點沒有對應的 Python 函式，它們是 Graph 的入口與出口，LangGraph 會自動處理。
LangGraph 為這兩個節點提供特別的常數 `START` 與 `END`，直接使用即可。

### 連接一般邊與條件邊

使用 `stateGraph.add_edge("from_node", "to_node")` 設定 Normal Edge

使用 [`stateGraph.add_conditional_edges("source_node", edge_func)`](https://docs.langchain.com/oss/python/langgraph/graph-api/#conditional-edges) 設定 Conditional Edge，並指定路由函式。

使用已註冊的節點名稱設定連線，並用 `START` 與 `END` 指定入口與結束位置。

```python
builder.add_edge(START, "node_1")
builder.add_conditional_edges("node_1", decide_mood)
builder.add_edge("node_2", END)
builder.add_edge("node_3", END)
```

### 顯示 Graph 的結構

編譯後可以顯示 Graph 的結構，查看 Graph 的節點與連線是否符合設計。

`graph.get_graph()` 可取得可繪製的 Graph 物件. 之後可使用其提供的 `draw_ascii()`、`draw_mermaid()`、`draw_mermaid_png()` 、`draw_png()` 等方法，將 Graph 以不同方式呈現。

在 ipython Notebook 中，使用 `display()` 顯示圖片，或使用 `print()` 顯示文字。

```python
from IPython.display import Image, display  

display(Image(graph.get_graph().draw_mermaid_png()))
```


### 編譯成可執行的 Graph

節點與連線設定完成後，呼叫 `stateGraph.compile()`，進行基本結構檢查並產生可執行的 `CompiledStateGraph` 物件。

```python
graph = builder.compile()
```

## 執行 Graph

編譯後的 `CompiledStateGraph` 物件實作 `Runnable()` 介面，提供 `invoke()` 方法執行 Graph。

執行時，我們必須傳入 Graph 的初始狀態。

### 6.4 傳入初始狀態

編譯後，使用 `invoke(input)` 傳入初始狀態，做為 Graph 的輸入。

此初始狀態會進入到 Graph state 中。

```python
initial_state = {"graph_state": "Hi, this is Lance."}
result = graph.invoke(initial_state)
print(result)
```

如果這次選到 `node_3`，輸出為：

```text
---Node 1---
---Node 3---
{'graph_state': 'Hi, this is Lance. I am sad!'}
```

如果選到 `node_2`，則為：

```text
---Node 1---
---Node 2---
{'graph_state': 'Hi, this is Lance. I am happy!'}
```

前兩行來自節點的 `print()`；最後一行來自 `print(result)`。原始 Notebook 保存的執行結果走的是 `node_3`，再次執行可能走另一個分支。

## Graph 的建構過程概覽

![](img/simple-graph-review-card.png)


## 參考資料

1. 本章主要教材：[本機 `simple-graph.ipynb`](/Users/hychen39/0work2/LangChain_Academy/lca-lgraph-foundations/module-1/simple-graph.ipynb)，LangChain Academy，Module 1。保留原始三節點、隨機路由與字串處理案例。
2. LangChain，[Graph API overview](https://docs.langchain.com/oss/python/langgraph/graph-api)：查核 State、預設 reducer、Node、Edge 與編譯概念。查閱日期：2026-09-08。
3. LangChain Academy，[Simple Graph 課程](https://academy.langchain.com/courses/take/intro-to-langgraph/lessons/58238187-lesson-2-simple-graph)：原始 Notebook 所附課程連結。

# State Schema

## 學習目標

- 使用 `TypedDict`、`dataclass`、Pydantic `BaseModel` 定義 State Schema。
- 比較三種型別的存取方式、預設值與驗證行為。
- 讓節點透過 partial update 更新部分狀態。

本章依據 `lg-state-schema/state_schema.ipynb`，沿用姓名與心情的範例。程式碼依序執行，後續範例會共用建圖與路由函式。

## 三種實作 State Schema 的 Python 型別

State Schema 定義 Graph 共用狀態的欄位與型別。節點讀取目前狀態、回傳更新內容，再由 LangGraph 套用更新。


功能 | TypedDict | dataclass | Pydantic BaseModel
--|---|---|---
建議| 適用於 90% 的使用情境| 需要預設值時適用| 僅在需要嚴格輸入驗證時適用
效能| ⚡ 最快（無執行期額外負擔）| ⚡ 快（極少執行期額外負擔）| 🐢 最慢（遞迴驗證額外負擔）
執行期驗證| ❌ 無| ❌ 無| 會驗證第一個節點的輸入
預設值| ❌ 複雜／非內建支援| 內建支援| 內建支援
語法風格| 字典語法（state["key"]）| 物件語法（state.key）| 物件語法（state.key）


官方文件主要使用 `TypedDict`；需要預設值時可選 `dataclass`，需要遞迴資料驗證時可選 Pydantic。
Pydantic 的驗證會增加執行成本。
[來源：LangGraph Schema](https://docs.langchain.com/oss/python/langgraph/graph-api#schema)

## 本章的 Example Graph

State 包含兩個欄位：

- `name`：姓名字串，節點會在後方加上 `" is ... "`。
- `mood`：由分支節點填入 `"happy"` 或 `"sad"`。

```mermaid
graph LR
    A([START]) --> B[Node 1]
    B -.-> C[Node 2]
    B -.-> D[Node 3]
    C --> E([END])
    D --> E
```

執行流程：

1. 使用者輸入姓名，例如 `"Lance"`。
2. `node_1` 將 `name` 更新為 `"Lance is ... "`。
3. 路由函式隨機選擇 `node_2` 或 `node_3`，各有 50% 機率。
4. `node_2` 將 `mood` 設為 `"happy"`；`node_3` 則設為 `"sad"`。
5. Graph 到達 `END`，回傳最終狀態。

## TypedDict 做為 State Schema

`TypedDict` 描述字典的欄位與型別，供 Pylance 等工具做靜態型別檢查。

執行時仍是一般 `dict`，不會依型別註記驗證資料。[來源：Python TypedDict](https://docs.python.org/3/library/typing.html#typing.TypedDict)

### 定義 State Schema

直接繼程 `TypedDict`, 之後定義自訂欄位及資料型態提示:

```python
from typing import Literal, TypedDict


class StateTypedDict(TypedDict, total=False):
    name: str
    mood: Literal["happy", "sad"]
```

`Literal` 列出欄位允許的值。本例以 `total=False` 宣告所有鍵都可省略，讓初始輸入只提供姓名。

`total=False` 表示鍵可以不存在，並不提供預設值。

讀取可能缺少的 `name` 時，使用 `state.get("name", "Unknown")` 提供備用值。

### 定義節點與路由函數

節點函數接收函數狀態字典，回傳要更新的欄位。路由函式回傳下一個節點名稱；本例的選擇只依隨機值決定。

節點函數只回傳要更新的部分屬性，Graph 會自動套用更新到 State schema. 

> 特別注意:
> Node 函數應使用 return 回傳更新的欄位, 不應直接修改 state 物件; 也就是說，Node 函數應該是純函數, 只有回傳值, 不應該有副作用去改變 state 物件.  


```python
import random

def node_1(state: StateTypedDict) -> dict:
    print("---Node 1---")
    return {"name": state.get("name", "Unknown") + " is ... "}


def node_2(state: StateTypedDict) -> dict:
    print("---Node 2---")
    return {"mood": "happy"}


def node_3(state: StateTypedDict) -> dict:
    print("---Node 3---")
    return {"mood": "sad"}


def decide_mood(state) -> Literal["node_2", "node_3"]:
    if random.random() < 0.5:
        return "node_2"
    return "node_3"
```

- `node_1` 讀取 `name`，若不存在則使用 `"Unknown"`。其回傳值只包含更新後的 `name` 欄位. 
- `node_2` 與 `node_3` 分別回傳 `"happy"` 與 `"sad"` 的心情。使用 `dict` 只回傳更新欄位。

### 建立 Graph

三種 schema 使用相同流程，因此將建圖步驟整理成 `build_graph()`。它接收 builder、三個節點函式與路由函式，回傳編譯後的 Graph。

```python
from langgraph.graph import END, START, StateGraph


def build_graph(
    builder: StateGraph,
    node_1_func,
    node_2_func,
    node_3_func,
    decide_mood_func,
):
    builder.add_node("node_1", node_1_func)
    builder.add_node("node_2", node_2_func)
    builder.add_node("node_3", node_3_func)

    builder.add_edge(START, "node_1")
    builder.add_conditional_edges("node_1", decide_mood_func)
    builder.add_edge("node_2", END)
    builder.add_edge("node_3", END)
    return builder.compile()


graphTypedDict = build_graph(
    StateGraph(StateTypedDict), node_1, node_2, node_3, decide_mood
)
```

`build_graph()` 使用傳入的 `*_func` 註冊節點與路由，讓後續範例能換用各自的函式。

在 notebook 中可顯示 Graph：

```python
from IPython.display import Image, display

display(Image(graphTypedDict.get_graph().draw_mermaid_png()))
```

### 執行 Graph

輸入只提供 `name`，`mood` 由分支節點補上。

```python
r1 = graphTypedDict.invoke({"name": "Lance"})
print(r1)
```

可能的結果如下；若選到 `node_3`，`mood` 會是 `"sad"`。

```text
---Node 1---
---Node 2---
{'name': 'Lance is ... ', 'mood': 'happy'}
```

## Dataclass as the State Schema

`dataclass` 可定義欄位預設值，並以 `state.name` 存取資料。它會產生初始化方法，但不會依欄位註記執行型別驗證。[來源：Python dataclasses](https://docs.python.org/3/library/dataclasses.html)

當要需要預設值時，`dataclass` 是比 `TypedDict` 更好的選擇。




### 定義 State Schema

定義一個 class, 並使用 `@dataclass` 裝飾器, 將其包裝成 dataclass:

```python
from dataclasses import dataclass

@dataclass
class StateDataClass:
    name: str
    mood: Literal["happy", "sad"] | None = None
```

`| None` 表示值可以是 `None`；`= None` 提供預設值，因此建立 `StateDataClass(name="Bob")` 時可以省略 `mood`。

可用以下語法建立 `StateDataclass` 物件:

```python
# 只提供必要欄位的值
stateDataclass = StateDataClass(name="Bob")
# 提供所有欄位的值
stateDataclass = StateDataClass(name="Bob", mood="happy")
```

### 定義節點並建立 Graph

節點接收 `StateDataClass` 物件，改用屬性語法讀取 `name`，仍以字典回傳更新的欄位。

```python
def node_1_ds(state: StateDataClass) -> dict:
    print("---Node 1---")
    return {"name": state.name + " is ... "}


def node_2_ds(state: StateDataClass) -> dict:
    print("---Node 2---")
    return {"mood": "happy"}


def node_3_ds(state: StateDataClass) -> dict:
    print("---Node 3---")
    return {"mood": "sad"}


graphDataClass = build_graph(
    StateGraph(StateDataClass),
    node_1_ds,
    node_2_ds,
    node_3_ds,
    decide_mood,
)
```

### 執行 Graph

以 dataclass 物件提供初始狀態，`invoke()` 回傳最終狀態字典。

```python
r2 = graphDataClass.invoke(StateDataClass(name="Bob"))
print(r2)
```

可能的結果：

```text
---Node 1---
---Node 2---
{'name': 'Bob is ... ', 'mood': 'happy'}
```

## Pydantic Model as the State Schema

Pydantic `BaseModel` 在建立模型(執行期 runtime)時驗證資料, 除了 Pylance 的靜態型別檢查。



### 定義 State Schema

繼承 `BaseModel` 來建立 Pydantic 模型。

`Field` 用來設定欄位描述與預設值。`name` 沒有預設值，因此必填；`mood` 預設為 `None`。[來源：Pydantic Fields](https://docs.pydantic.dev/latest/concepts/fields/)

```python
from pydantic import BaseModel, Field, ValidationError


class StatePydanticModel(BaseModel):
    name: str = Field(description="姓名")
    mood: Literal["happy", "sad"] | None = Field(
        default=None, description="心情，None 表示尚未決定"
    )
```

Pydantic 允許對指定的欄位自訂驗證器，可參考 [Validators, Pydantic Docs](https://pydantic.dev/docs/validation/dev/concepts/validators/)
### 檢查不合法的輸入

建立模型時傳入 `"excited"`，會觸發 `ValidationError`。

```python
try:
    StatePydanticModel(name="Eve", mood="excited")
except ValidationError as e:
    print(e)
```

錯誤訊息會指出 `mood` 應為 `"happy"` 或 `"sad"`。這項檢查發生在模型建立時，尚未執行 Graph。

```
Validation error: 1 validation error for StatePydanticModel
mood
  Input should be 'happy' or 'sad' [type=literal_error, input_value='excited', input_type=str]
    For further information visit https://errors.pydantic.dev/2.13/v/literal_error
```

### 定義節點並建立 Graph

節點接收 Pydantic 模型，以 `state.name` 讀取姓名，再回傳更新字典。

```python
def node_1_pm(state: StatePydanticModel) -> dict:
    print("---Node 1---")
    return {"name": state.name + " is ... "}


def node_2_pm(state: StatePydanticModel) -> dict:
    print("---Node 2---")
    return {"mood": "happy"}


def node_3_pm(state: StatePydanticModel) -> dict:
    print("---Node 3---")
    return {"mood": "sad"}


graphPydanticModel = build_graph(
    StateGraph(StatePydanticModel),
    node_1_pm,
    node_2_pm,
    node_3_pm,
    decide_mood,
)
```

### 執行 Graph

```python
r3 = graphPydanticModel.invoke(StatePydanticModel(name="Charlie"))
print(r3)
```

可能的結果：

```text
---Node 1---
---Node 3---
{'name': 'Charlie is ... ', 'mood': 'sad'}
```

> 使用注意:
> 依官方指南，Graph 的 Pydantic 驗證發生於第一個節點的輸入；
> 後續節點與輸出不保證自動驗證，`invoke()` 的結果仍是字典。
> [來源：Use Pydantic models for graph state](https://docs.langchain.com/oss/python/langgraph/use-graph-api#use-pydantic-models-for-graph-state)

使用 Pydantic Model 的副作用:

| 影響 | 實際後果 |
|---|---|
| **驗證範圍有限** | 文件目前寫明：只驗證第一個節點的輸入，後續節點與最終輸出不保證驗證。不能只靠 schema 防止節點寫入錯誤資料。 |
| **增加執行成本** | 巢狀 model 的遞迴驗證可能較慢；state 很大時需要留意。 |
| **自動轉換型別** | 例如 `int` 欄位收到 `"42"`，可能轉成 `42`；資料通過驗證，不代表原始型別正確。 |
| **輸入與輸出形式不同** | 節點收到 model，可用 `state.count`；`graph.invoke()` 的最外層結果仍是 `dict`，使用 `result["count"]`。 |
| **錯誤定位較不直接** | 文件指出，Pydantic 的驗證錯誤資訊不會指出發生於哪個節點，需要搭配執行紀錄判讀。 |
| **訊息序列化需要正確型別** | state 包含 LangChain messages 時，文件建議使用 `AnyMessage`，以保留不同訊息類型的序列化／反序列化資訊。 |

建議是：
- 一般內部 state 用 TypedDict；需要驗證的外部輸入、工具結果或最終輸出，再明確使用 Pydantic。 
- 例如需要保證最終結果符合模型，可在回傳給呼叫端之前執行.
- Ref: [Use the graph API - Docs by LangChain](https://docs.langchain.com/oss/python/langgraph/use-graph-api)


## State 的 Partial Update

前面三種 schema 的節點都只回傳部分欄位，這就是 **partial update（部分更新）**。節點產生更新字典，LangGraph 負責套用到共用狀態。

以 TypedDict 範例選到 `node_2` 為例：

| 階段 | 輸入或節點回傳值 | 套用後的 State |
|---|---|---|
| 初始輸入 | `{"name": "Lance"}` | `{"name": "Lance"}` |
| `node_1` | `{"name": "Lance is ... "}` | `{"name": "Lance is ... "}` |
| `node_2` | `{"mood": "happy"}` | `{"name": "Lance is ... ", "mood": "happy"}` |

預設更新規則：回傳的欄位覆寫原值，未回傳的欄位保留。

自訂 reducer（欄位更新函式）則可改變合併方式。[來源：LangGraph Reducers](https://docs.langchain.com/oss/python/langgraph/graph-api#reducers). 
reducer 將會在下一章節介紹。

Partial update 是 LangGraph 的更新機制，三種 schema 都能使用。

`total=False` 控制 TypedDict 的鍵是否可省略；dataclass 與 Pydantic 的預設值控制物件初始化時可省略哪些參數。

## 參考資料

- 本章 notebook：`ai_agent_course/notebooks/lg-state-schema/state_schema.ipynb`。
- [LangGraph：Graph API overview — Schema](https://docs.langchain.com/oss/python/langgraph/graph-api#schema)
- [LangGraph：Graph API overview — Reducers](https://docs.langchain.com/oss/python/langgraph/graph-api#reducers)
- [LangGraph：Use Pydantic models for graph state](https://docs.langchain.com/oss/python/langgraph/use-graph-api#use-pydantic-models-for-graph-state)
- [Python：TypedDict](https://docs.python.org/3/library/typing.html#typing.TypedDict)
- [Python：dataclasses](https://docs.python.org/3/library/dataclasses.html)
- [Pydantic：Fields](https://docs.pydantic.dev/latest/concepts/fields/)

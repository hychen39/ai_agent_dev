# Graph 狀態結構(State Schema)

## 學習目標

- 使用 `TypedDict`、`dataclass`、Pydantic `BaseModel` 定義 State Schema。
- 比較三種型別的存取方式、預設值與驗證行為。
- 讓節點透過 partial update 更新部分狀態。

本章沿用 Lesson 2: [State, Node, Edge: Creating a simple graph](2_langgraph/intro_langgraph/simple_graph.md) 中的 Graph 結構，輸入姓名，隨機決定心情，回傳最終姓名及其心情。
但是，姓名與心情分別存在兩個欄位，沒有串成單一字串。


## 三種實作 State Schema 的 Python 型別

State Schema 定義 Graph 各節點共用狀態的欄位與型別。

有三種方式可實作 State Schema：
- `TypedDict`：Python 3.8+ 的型別註記，提供靜態型別檢查，但不會在執行期驗證資料。
- `dataclass`：Python 3.7+ 的資料類別，提供欄位預設值，但不會在執行期驗證資料。
- Pydantic `BaseModel`：提供欄位預設值與執行期驗證資料。

三者的語法風格有所不同，使用情境也不同。以下比較表格整理三者的差異：

功能 | TypedDict | dataclass | Pydantic BaseModel
--|---|---|---
建議| 適用於大部份的情境| 需要預設值時適用| 僅在需要**嚴格輸入驗證**時適用
效能| ⚡ 最快（無執行期額外負擔）| ⚡ 快（極少執行期額外負擔）| 🐢 最慢（遞迴驗證額外負擔）
執行期驗證| ❌ 無| ❌ 無| 會**驗證第一個節點的輸入**
預設值| ❌ 複雜／非內建支援| 內建支援| 內建支援
語法風格| 字典語法（state["key"]）| 物件語法（state.key）| 物件語法（state.key）


官方文件主要使用 `TypedDict`；需要預設值時可選 `dataclass`，需要遞迴資料驗證時可選 Pydantic。
Pydantic 的驗證會增加執行成本。
[來源：LangGraph Schema](https://docs.langchain.com/oss/python/langgraph/graph-api#schema)

## Example Graph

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

直接繼承 `TypedDict`, 之後定義自訂欄位及資料型態提示:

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

節點函數接收函數狀態字典，回傳要更新的欄位。

路由函式回傳下一個節點名稱；本例的選擇只依隨機值決定。

節點函數只回傳要更新的部分屬性，LangGraph 會自動套用更新到 State schema. 

> !! 特別注意 !!
> Node 函數應使用 return 回傳更新的欄位, 不應直接修改 state 物件; 
> 換包話說，Node 函數應該是純函數, 只有回傳值, 不應該有副作用去改變 state 物件.  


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

## Routing function: decide next node based on random choice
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

## 使用 Dataclass 做為 State Schema

`dataclass` 可定義欄位預設值，並以 `state.name` 存取資料。
它會產生初始化方法，但不會依欄位註記執行型別驗證。[來源：Python dataclasses](https://docs.python.org/3/library/dataclasses.html)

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

- `name` 設計成必要欄位，沒有預設值。`mood` 設計成可選欄位，預設為 `None`。
- `|` 代表聯合型別，`Literal["happy", "sad"] | None` 表示 `mood` 欄位可以是 `"happy"`、`"sad"` 或 `None`。
- `= None` 提供預設值，因此建立 `StateDataClass(name="Bob")` 時可以省略 `mood`。

可用以下語法建立 `StateDataclass` 物件:

```python
# 只提供必要欄位的值
stateDataclass = StateDataClass(name="Bob")
# 提供所有欄位的值
stateDataclass = StateDataClass(name="Bob", mood="happy")
```

### 定義節點並建立 Graph

使用 `dataclass` 後，語法風格改為物件屬性存取，`state.name` 與 `state.mood`； 不再使用字典語法 `state["name"]`。

節點接收 `StateDataClass` 物件，改用屬性語法讀取 `name`，但仍以字典回傳更新的欄位。

**dict 與 data class 間的轉換全部由 LangGraph 負責，節點不需要自行轉換。**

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

## 使用 Pydantic Model 做為 State Schema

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


### 自訂欄位資料驗證器

Pydantic 允許對指定的欄位自訂驗證器，可參考 [Validators, Pydantic Docs](https://pydantic.dev/docs/validation/dev/concepts/validators/)

在同個類別的定義中，使用 `@field_validator('欄位名稱')` 裝飾器，定義驗證函式。

`@classmethod` 讓驗證函式成為類別方法，在**建立類別實例中**使用。驗證函式接收欄位值，若不合法則丟出 `ValueError`。

```python
# Custom validation can be added here if needed
    @field_validator('mood')
    @classmethod
    def validate_mood(cls, value):
        # Ensure the mood is either "happy" or "sad"
        if value not in ["happy", "sad"]:
            raise ValueError("Each mood must be either 'happy' or 'sad'")
        return value
```


當建立類別的實例時，傳入 `"excited"` , 一個清單以外的值, 會觸發ValidationError`。

```python
# 執行期檢查資料型態
# 初始化一個不合法的 mood 值，觸發驗證錯誤
try:
    invalid_state = StatePydanticModel(name="Eve", mood="excited")  # This will raise a validation error
except ValueError as e:
    print(f"Validation error: {e}")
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

**LangGraph 會自動將 TypedDict 的 State 資料 轉成 Pydantic 模型，注入節點函式。**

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

前面三種 schema 的節點都只回傳部分欄位，這就是 **partial update（部分更新）**。

節點產生更新字典，LangGraph 負責套用到共用狀態。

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


### 節點輸入的自動型態轉換

LangGraph 在共用狀態中以 channel 管理各欄位的值。
channel 是執行引擎用來保存和更新某個狀態欄位的機制。
  - 每個 channel 有自己的名稱、目前值和更新規則。 

本章的 `name` 和 `mood` 各有一個 channel。呼叫節點前，LangGraph 會讀取目前的欄位值。

若節點的輸入 schema 是 dataclass 或 Pydantic model，LangGraph 就用這些值建立物件，讓節點能以 `state.name` 讀取資料。

節點回傳的 `{"mood": "happy"}` 是部分更新。LangGraph 依 `mood` 的更新規則將新值寫入對應的 channel，並保留 `name` 的現值。執行下一個節點時，LangGraph 再依該節點的輸入 schema 準備輸入。

### LangGraph 更新 channel 的方式

Python 中的 `Checkpoint` 是 `TypedDict`，其中 `checkpoint["channel_values"]` 是 `dict[str, Any]`，保存 State 中的每個欄位值。

LangGraph 將每個欄位值視為一個 channel，節點回傳的更新字典會依欄位名稱對應到 channel 名稱，將新值寫入對應的 channel。

例如, 目前某個節點中的 `checkpoint["channel_values"]` 假設是

```python
{
    "name": "Bob is ... ",
    "mood": "happy"
}
```

則在 partial update 時，要更新 `mood` 時，LangGraph 會將新值寫入 `checkpoint["channel_values"]["mood"]`，而不影響 `name` 的值。

### 儲存 state 的格式

啟用 checkpointer 後，LangGraph 會建立並儲存 checkpoint（狀態快照），供後續讀取或恢復執行。

寫入儲存後端的格式由 checkpointer 和 serializer 決定。例如，預設的 `JsonPlusSerializer` 可用 MessagePack 將資料編碼成位元組。恢復執行時，LangGraph 讀取還原的欄位值，再依下一個節點的輸入 schema 準備輸入。

MessagePack 是一種二進位資料序列化格式，可將結構化資料編碼成位元組，以供儲存或傳輸，並可透過反序列化還原資料。相較於 JSON 的文字編碼，MessagePack 通常具有較精簡的資料表示方式。

![](img/custom_scheme_conversion.png)

## 參考資料

- 本章 notebook：`ai_agent_course/notebooks/lg-state-schema/state_schema.ipynb`。
- [LangGraph：Graph API overview — Schema](https://docs.langchain.com/oss/python/langgraph/graph-api#schema)
- [LangGraph：Graph API overview — Reducers](https://docs.langchain.com/oss/python/langgraph/graph-api#reducers)
- [LangGraph：Use Pydantic models for graph state](https://docs.langchain.com/oss/python/langgraph/use-graph-api#use-pydantic-models-for-graph-state)
- [LangGraph：Graph API overview — State](https://docs.langchain.com/oss/python/langgraph/graph-api#state)
- [LangGraph：Checkpoint API](https://reference.langchain.com/python/langgraph.checkpoint/base/Checkpoint)
- [LangGraph：Checkpoint serialization](https://reference.langchain.com/python/langgraph/checkpoints#serialization)
- [Python：TypedDict](https://docs.python.org/3/library/typing.html#typing.TypedDict)
- [Python：dataclasses](https://docs.python.org/3/library/dataclasses.html)
- [Pydantic：Fields](https://docs.pydantic.dev/latest/concepts/fields/)

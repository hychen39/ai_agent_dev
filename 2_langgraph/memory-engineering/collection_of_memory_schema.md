# Collection of Memory Schema：維護多筆相同結構的記憶集合

## 學習目標

- 以 Collection 儲存具有相同 Schema、可獨立異動的記憶。
- 使用 Trustcall 新增、更新及刪除結果。
- 依回傳物件與 metadata 將變更寫回 Store

## 一、Use Case 與資料結構

Travel Chatbot 需要記住使用者想去的景點。
這些項目各自可能新增、修改或移除。

這些清單會隨時間異動，因此不適合單一檔案 (ex. profile) 儲存。

本章採用 Collection：把一群相同結構的記憶拆成多份文件，每份文件有自己的 ID。

概念示意：

`Record_1` 等名稱代表文件的 ID (做為 key)。

```text
Collection: travel_memories
├── Record_1
│   ├── type: 景點
│   ├── name: 清水寺
│   └── note: 想去參觀
├── Record_2
│   ├── type: 餐廳
│   ├── name: 鰻魚飯店
│   └── note: 想品嚐
└── Record_3
    ├── type: 商品
    ├── name: 京都陶器
    └── note: 想購買
```


我們
- 使用 LangGraph Store 來儲存 Collection 的資料。
- 使用 Trustcall 來產生 JSON Patch Docs 
- 程式再依 JSON Patch Docs 呼叫 Store 寫入或刪除文件。


| 元件 | 責任 |
| --- | --- |
| 單筆記憶 Schema | 定義一份文件的欄位與驗證規則 |
| Trustcall extractor（抽取器） | 呼叫模型，處理結構驗證與文件修補，回傳變更結果 |
| 應用程式 | 選取輸入訊息、配置新文件 ID，執行新增、更新及刪除 |
| Store | 依 namespace 與文件 ID 保存、讀取或移除文件 |

## 二、Test Case：小明的兩輪對話

### 2.1 第一輪：建立日本與韓國的願望

> **小明**：我最近想去日本和韓國旅遊。去京都時，我想參觀清水寺。
>
> **Chatbot**：清水寺很適合安排半天的行程，周邊還有二年坂和三年坂可以一起逛。還有其他想去的地方嗎？
>
> **小明**：我也想去奈良看東大寺和奈良公園的小鹿。
>
> **Chatbot**：好的，我記下你想去奈良的東大寺和奈良公園。韓國有想去的景點嗎？
>
> **小明**：有，我想去首爾的景福宮，也想去釜山的海雲台。
>
> **Chatbot**：了解，你想去韓國的景福宮和海雲台。之後我可以根據這些景點，幫你規劃日本和韓國的旅遊行程。

使用者明確表達五個景點願望：清水寺、東大寺、奈良公園、景福宮與海雲台。二年坂與三年坂只有 Chatbot 提及，因此不應加入願望清單。

### 2.2 第二輪：新增、更新與刪除

第二輪新增泰國景點的案例，並要求更新奈良公園的活動，刪除已去過的清水寺。

> **小明**：我最近也想去泰國旅遊，想參觀曼谷的大皇宮和鄭王廟。
>
> **Chatbot**：好的，我記下你想去曼谷的大皇宮和鄭王廟。還有其他想去的地方嗎？
>
> **小明**：我也想去清邁看雙龍寺。
>
> **Chatbot**：了解，你想去泰國的曼谷大皇宮、鄭王廟，以及清邁的雙龍寺。
>
> **小明**：另外，先前奈良公園的行程改成餵小鹿，不只是看小鹿。
>
> **Chatbot**：好的，已將奈良公園的活動更新為餵小鹿。
>
> **小明**：京都清水寺我去過了，移除它吧。

| 使用者資訊 | 預期文件變化 |
| --- | --- |
| 想去大皇宮、鄭王廟、雙龍寺 | 新增三份文件 |
| 奈良公園改成餵小鹿 | 更新原文件的活動，沿用原 ID |
| 移除清水寺 | 刪除原 ID 對應的文件 |
| 未提及東大寺、景福宮與海雲台 | 保留原文件 |

## 三、使用程序與實作準備

1. 定義單筆記憶的結構 (MemoryRecord)
2. 建立 extractor, 啟用 enable_inserts, enable_deletes, enable_updates(預設啟用) 選項
3. 取得現有記憶集合 (existing) 並轉換成 list of tuple `(文件 ID, Schema 名稱, 文件內容)` 格式
4. 取得新對話中的使用者訊息
5. 將新訊息與現有記憶集合傳入 extractor，產生新增、更新或刪除結果
6. 將結果合併回 Store，更新沿用原 ID，新增配置新 ID，刪除指定原 ID



### 3.1 定義單筆記憶 `WishedItem`

`WishedItem` 是旅遊願望的 Pydantic Schema。


```python
# Define the memory schema

from typing import Literal

from pydantic import BaseModel, Field


class WishedItem(BaseModel):
    type: Literal["spot", "restaurant"] = Field(description="Type of the wished item, can be 'spot' or 'restaurant'")
    name: str = Field(description="Names of the tourist spot, restaurant, or activity")
    activity: str | None = Field(description="Activity or experience associated with the wished spot or restaurant. Optional, can be None if not specified")
    country: str | None = Field(description="Country of the wished item. Optional, can be None if not specified")
    note: str | None = Field(description="Additional notes or comments about the wished item. Optional, can be None if not specified")
```

| 欄位 | 用途 |
| --- | --- |
| `type` | 類別，限 `spot` 或 `restaurant` |
| `name` | 景點、餐廳或活動名稱 |
| `activity` | 使用者想進行的活動，例如「看小鹿」 |
| `country` | 項目所在國家 |
| `note` | 與該項目相關的補充資訊 |



### 3.2 建立 Store 與 namespace

`namespace` 是一組用來定位集合的字串。

本例以使用者 ID 和集合名稱組成 `(user_id, "travel_wishlist")`。同一個 namespace 內，再以不同 key 區分各份文件。

```python
# Create the Memory Store

from langgraph.store.memory import InMemoryStore

store = InMemoryStore()

# Set the namespace
user_id = "user_10"
namespace = (user_id, "travel_wishlist")
```


### 3.3 建立抽取器並指定操作規則

模型負責判斷哪些資訊屬於新增、更新或刪除。

Prompt 以一個旅遊願望 `WishedItem` 作為文件單位, 並規範建立、更新與刪除時要產生的物件:

- `WishedItem`：建立新願望時回傳完整文件。
- `PatchDoc`：依既有文件 ID 提出欄位修補時回傳。
- `RemoveDoc`：指定要移除的既有文件 ID 時回傳。


```python
from langchain.chat_models import init_chat_model
from trustcall import create_extractor

model = init_chat_model(model="gpt-5-nano")

system_prompt = """
Extract travel wishes explicitly expressed or confirmed by the user.
Each document is one WishedItem: a tourist spot, restaurant, or activity.

- New item: call WishedItem once per item.
- Existing item with new information: call PatchDoc using its exact
  existing document ID. Patch fields directly, such as /note or /activity.
- Unchanged item: skip it. Avoid duplicates and preserve existing details.
- Removed item: when the user explicitly asks to remove an existing item,
  call RemoveDoc using its exact existing document ID.
  Do not write "removed" in note or use PatchDoc to represent deletion.

Never invent document IDs or use a wishlist wrapper or /WishedItems/-.
Use the item's country and put relevant user-provided details in note.
Ignore assistant-only suggestions and do not invent details.
"""

extractor = create_extractor(
    llm=model,
    tools=[WishedItem],
    tool_choice="any",
    enable_inserts=True,
    enable_deletes=True,
)
```

建立 extractor 時要設定的參數:

- `tool_choice="any"` 允許多次呼叫同一個工具(至少一次)，以產生多份文件。
- `enable_inserts=True` 允許有既有文件時仍新增文件；
- `enable_updates` 預設為 `True`；
- `enable_deletes=True` 允許提出刪除。


## 四、第一輪：抽取並儲存新願望

### 4.1 轉換訊息並選取使用者內容

對話以包含 `role`、`content` 的字典表示。`convert_messages()` 將其轉成 LangChain 訊息物件：使用者訊息為 `HumanMessage`，助理訊息為 `AIMessage`。之後只選取 `HumanMessage`，讓本例的願望來源限定為使用者原話。

```python
# Convert the dict messages to a list of HumanMessage and AIMessage objects
from langchain.messages import HumanMessage, AIMessage

def convert_messages(messages):
    converted_messages = []
    for message in messages:
        if message["role"] == "user":
            converted_messages.append(HumanMessage(content=message["content"]))
        elif message["role"] == "assistant":
            converted_messages.append(AIMessage(content=message["content"]))
    return converted_messages

convert_messages_first_turn  = convert_messages(messages_first_turn)
```

第一輪尚無既有文件，呼叫抽取器時只提供 System Prompt 與使用者訊息，不傳入 `existing`。

```python
from langchain.messages import SystemMessage


# extract the human message only from the first turn of conversation
human_messages_first_turn = [msg for msg in convert_messages_first_turn if isinstance(msg, HumanMessage)]

# Generate the JSON doc patch for the first turn of conversation
json_doc_patch_first_turn = extractor.invoke(
    input={"messages": [SystemMessage(content=system_prompt)] + human_messages_first_turn}
)
json_doc_patch_first_turn
```

### 4.2 讀取抽取結果

查看 `json_doc_patch_first_turn['responses']`, 可以看到五份 `WishedItem`，對應使用者明確表達的願望。

```
type='spot' name='清水寺' activity='參觀' country='Japan' note='京都著名佛教寺廟，欣賞懸空木造舞台與京都市景。'
type='spot' name='東大寺' activity='參觀' country='Japan' note='奈良的世界文化遺產，參觀大佛與周邊景點。'
type='spot' name='奈良公園' activity='看小鹿' country='Japan' note='奈良公園的自然風光，觀賞與鹿群互動，留意喂食規定。'
type='spot' name='景福宮' activity='參觀' country='South Korea' note='首爾著名王宮，了解朝鮮歷史與宮廷文化。'
type='spot' name='海雲台海灘' activity='參觀/遊玩海灘' country='South Korea' note='釜山著名海灘，沿海濱步道散步並欣賞海景。'
```

查看 `json_doc_patch_first_turn['response_metadata']`, 可看到這五份文件的呼叫 ID，新增文件沒有 `json_doc_id`。

```
[{'id': 'call_wulm3BqHR7CqDUEHwaGDsuLo'},
  {'id': 'call_g2OEF95W50YtvU619Kz1T3Y0'},
  {'id': 'call_wtG2MImeEJeT7igRDee4mvna'},
  {'id': 'call_quXJCeGceZPSn5P29VM5rnKF'},
  {'id': 'call_xA2ADgRt1GFDbrxCbb4fQZPv'}]
```

三則使用者訊息產生了五份文件，符合按項目拆分的案例目的。


### 4.3 配置文件 ID 並寫入 Store

每個新物件都需要獨立的 key。程式以 `uuid.uuid4()` 產生 ID，並以 `model_dump()` 將 Pydantic 物件轉成字典後交給 `store.put()`。

```python
# Must assign a unique ID as key for each WishedItem memory
# Save as the Python dictionary to the memory store (not the Pydantic model instance)

import uuid

responses:list[BaseModel] = json_doc_patch_first_turn['responses']

for item in json_doc_patch_first_turn['responses']:
    # Use UUID as the unique key
    doc_id = str(uuid.uuid4())
    store.put(namespace, key=doc_id, value=item.model_dump())

# Show the docs in the namespace
store.search(namespace)
```

執行結果:

```
[Item(namespace=['user_10', 'travel_wishlist'], key='31caccd3-68ff-475e-9d53-1bd15e6b2404', value={'type': 'spot', 'name': '清水寺', 'activity': '參觀', 'country': 'Japan', 'note': '京都著名佛教寺廟，欣賞懸空木造舞台與京都市景。'}, created_at='2026-09-23T02:11:41.917525+00:00', updated_at='2026-09-23T02:11:41.917533+00:00', score=None),
 Item(namespace=['user_10', 'travel_wishlist'], key='07840a77-828d-48d8-a4f1-24381cecb231', value={'type': 'spot', 'name': '東大寺', 'activity': '參觀', 'country': 'Japan', 'note': '奈良的世界文化遺產，參觀大佛與周邊景點。'}, created_at='2026-09-23T02:11:41.917690+00:00', updated_at='2026-09-23T02:11:41.917692+00:00', score=None),
 Item(namespace=['user_10', 'travel_wishlist'], key='6de967f7-d6a0-45b7-8a09-7789b147828f', value={'type': 'spot', 'name': '奈良公園', 'activity': '看小鹿', 'country': 'Japan', 'note': '奈良公園的自然風光，觀賞與鹿群互動，留意喂食規定。'}, created_at='2026-09-23T02:11:41.917714+00:00', updated_at='2026-09-23T02:11:41.917714+00:00', score=None),
 Item(namespace=['user_10', 'travel_wishlist'], key='6e2d106c-7dea-4943-9de4-e452724cdfcd', value={'type': 'spot', 'name': '景福宮', 'activity': '參觀', 'country': 'South Korea', 'note': '首爾著名王宮，了解朝鮮歷史與宮廷文化。'}, created_at='2026-09-23T02:11:41.917733+00:00', updated_at='2026-09-23T02:11:41.917733+00:00', score=None),
 Item(namespace=['user_10', 'travel_wishlist'], key='527fa5fd-17de-4d22-89e4-d21d94e756fd', value={'type': 'spot', 'name': '海雲台海灘', 'activity': '參觀/遊玩海灘', 'country': 'South Korea', 'note': '釜山著名海灘，沿海濱步道散步並欣賞海景。'}, created_at='2026-09-23T02:11:41.917746+00:00', updated_at='2026-09-23T02:11:41.917746+00:00', score=None)]
```


## 五、第二輪對話

### 5.1 讀取 Store 並建立 `existing`

1. 將第二輪的使用者訊息轉成 LangChain 訊息物件。
2. 取得現有的 WishedItem 文件 

```
convert_messages_second_turn = convert_messages(messages_second_turn)
existing_memories = store.search(namespace)
```

之後，將 `existing_memories` 轉成三元組列表，做為 Trustcall 的 `existing` 參數的輸入:

```python
existing_memories_tuples = [
    (item.key, "WishedItem", item.value)
        for item in existing_memories
    ] if existing_memories else None
```

`store.search(namespace)` 回傳的 Item 內包含 `key` 與 `value` 的項目。
- `key` 是文件 ID，`value` 是先前保存的字典。


Trustcall 接收的 `existing` 以三元組列表表示：

```text
(文件 ID, Schema 名稱, 文件內容)
```

Schema 名稱用來識別資料結構，本例為 `WishedItem`

`existing_memories_tuples` 的部份資料如下:

```
[('31caccd3-68ff-475e-9d53-1bd15e6b2404',
  'WishedItem',
  {'type': 'spot',
   'name': '清水寺',
   'activity': '參觀',
   'country': 'Japan',
   'note': '京都著名佛教寺廟，欣賞懸空木造舞台與京都市景。'}),
 ('07840a77-828d-48d8-a4f1-24381cecb231',
  'WishedItem',
  {'type': 'spot',
   'name': '東大寺',
   'activity': '參觀',
   'country': 'Japan',
   'note': '奈良的世界文化遺產，參觀大佛與周邊景點。'}),
   ...
]
```

### 5.2 送入第二輪訊息

第二輪仍只選取使用者訊息，再將既有文件一併交給抽取器。

模型依據新訊息判斷變更，Trustcall 將修補套用到既有文件後回傳結果。

```python
# Filter the human message only from the second turn of conversation
human_messages_second_turn = [msg for msg in convert_messages_second_turn if isinstance(msg, HumanMessage)]

# Generate the patched JSON doc for the second turn of conversation, using the existing memories as context
json_doc_patch_second_turn = extractor.invoke(
    {
        "messages": [SystemMessage(content=system_prompt)] + human_messages_second_turn,
        "existing": existing_memories_tuples,
    }
)
json_doc_patch_second_turn['responses']
```

若過程中出現 `Cannot find a matching document`，表示模型產生的文件 ID 與 `existing` 中的 ID 不符。
此時，需要調整 System Prompt，明確要求模型沿用既有文件 ID. 



### 5.3 查看 `responses` 與 `response_metadata`

使用以下指令查看 Trustcall 回應的 `responses`:

```py
json_doc_patch_second_turn['responses']
```


有一個 `RemoveDoc` 物件，表示要刪除清水寺；有四個 `WishedItem` 物件，表示新增或更新的願望。

`RemoveDoc` 物件內要刪除的 `json_doc_id`. 

```
[RemoveDoc(json_doc_id='31caccd3-68ff-475e-9d53-1bd15e6b2404'),
 WishedItem(type='spot', name='奈良公園', activity='餵小鹿', country='Japan', note='奈良公園的自然風光，餵小鹿互動，請遵守喂食規定。'),
 WishedItem(type='spot', name='大皇宮', activity='參觀', country='Thailand', note=None),
 WishedItem(type='spot', name='鄭王廟', activity='參觀', country='Thailand', note=None),
 WishedItem(type='spot', name='雙龍寺', activity='參觀', country='Thailand', note=None)]
```

對於新增或更新的項目，必須再查看 `response_metadata`. 

使用以下指令查看 `response_metadata`:

```py
json_doc_patch_second_turn['response_metadata']
```

`metadata` 的資料依序對應 `responses` 的物件。

第二個文件有 `json_doc_id` 表示要更新既有文件，其他三個文件沒有 `json_doc_id`，表示要新增文件。

```
[{'id': 'call_VoG7fu5t5FYTxTZruIXiJ1pH'},
 {'id': 'call_l9v967CEriCyqkKnod2EuIWv',
  'json_doc_id': '6de967f7-d6a0-45b7-8a09-7789b147828f'},
 {'id': 'call_MSqdCSqOE4yEAEOzzC22A6A0'},
 {'id': 'call_RwExZzqyPoIj0gZUk41kdslo'},
 {'id': 'call_bmo10X0BuPqspDL4RCoVa1Si'}]
```

## 六、將變更合併回 Store

### 6.1 分別處理刪除、新增與更新

變更合併回 Store 的規則如下:
- `RemoveDoc`: 使用 `store.delete()` 刪除文件
- `WishedItem`:
  - 若 `metadata` 有 `json_doc_id`，表示要更新既有文件，沿用原 ID。
  - 若 `metadata` 沒有 `json_doc_id`，表示要新增文件，配置新 ID。


```python
# Merge the responses to the existing memories in the memory store
# Operations include: RemoveDoc, and WishedItem (new memory or updated memory)

responses = json_doc_patch_second_turn['responses']
responses_metadata = json_doc_patch_second_turn['response_metadata']

# 用 zip() 將 responses 與 responses_metadata 配對，一次走訪兩個 list.
for r, metadata in zip(responses, responses_metadata):
    if type(r).__name__ == "RemoveDoc":
        # Remove the existing memory from the memory store
        store.delete(namespace, r.json_doc_id)
    else:
        # Insert or update the existing memory in the memory store
        # 從 metadata 取得 json_doc_id，若沒有則產生新 ID
        doc_id = metadata.get("json_doc_id") or str(uuid.uuid4())
        # 寫入 Store
        store.put(namespace, key=doc_id, value=r.model_dump())
```

### 6.2 檢查 Store 的資料變化

寫入後重新搜尋 Store，檢查文件名稱、ID 與欄位內容。

```python
# Show the updated store
for i in store.search(namespace):
    print(i)
```


## 七、通用的 Collection 增量維護樣態

前面的 `WishedItem` 是旅遊案例。將 Schema 換成應用程式自行定義的 `MemoryRecord`，仍可沿用「讀取既有文件 → 產生逐筆變更 → 寫回 Store」的流程。



```python
import uuid
from langchain.messages import HumanMessage, SystemMessage
from trustcall import create_extractor



# 1. 定義單筆記憶的結構
class MemoryRecord:
    # 依應用需求定義欄位與驗證規則
    ...


# 2. 設定 schema name, collection name 與 namespace
schema_name = MemoryRecord.__name__
collection_name = "your_collection_name"
namespace = (user_id, collection_name)

# 3. 建立 extractor
extractor = create_extractor(
    llm=model,
    tools=[MemoryRecord],
    tool_choice="any",
    enable_inserts=True,
    enable_deletes=True,
)

# 4. 建立 Extractor 的 System Prompt，說明如何產生 JSON Patch Docs
instructions = f"""
根據使用者提供的資訊，維護記憶集合。
每份文件代表一筆符合 {schema_name} 的獨立記憶。

- 新記憶：每筆各呼叫一次 {schema_name} tool。
- 既有記憶有新資訊：使用該文件的精確 ID 呼叫 PatchDoc。
- 既有記憶未變更：略過，保留原有內容。
- 使用者明確要求移除：使用該文件的精確 ID 呼叫 RemoveDoc。

避免重複記憶，保留未受影響的欄位。
不要編造文件 ID 或使用者未提供的資訊。
"""

# 3. 根據新對話更新集合
def update_memory_collection(conversation):

    # A. 讀取既有記憶
    memories = store.search(namespace)

    # existing 的格式：
    # [(文件 ID, Schema 名稱, 文件內容), ...]
    existing_memories = [
        (memory.key, schema_name, memory.value)
        for memory in memories
    ]

    # B. 準備輸入
    user_messages = [
        message for message in convert_messages(conversation)
        if isinstance(message, HumanMessage)
    ]

    extractor_input = {
        "messages": [SystemMessage(content=instructions)] + user_messages
    }
    # 首次建立集合時省略 existing。
    if existing_memories:
        extractor_input["existing"] = existing_memories

    # C. Trustcall 產生新增、更新或刪除結果
    result = extractor.invoke(extractor_input)

    # D. 將結果寫回 Store
    for response, metadata in zip(
        result["responses"], result["response_metadata"]
    ):
        if type(response).__name__ == "RemoveDoc":
            store.delete(namespace, response.json_doc_id)
        else:
            if "json_doc_id" in metadata:
                doc_id = metadata["json_doc_id"]
            else:
                doc_id = str(uuid.uuid4())
            # 寫入 Store    
            store.put(
                namespace,
                key=doc_id,
                value=response.model_dump(),
            )

    # 回傳抽取結果供呼叫端檢查(optional)
    return result
```


將此流程放入對話 Graph 的寫入節點，可接續閱讀 [用 Hot Path 同時更新 Profile 及 Collection](hot-path-collection.md)。本章先完成獨立的 Collection 維護，不重複 Graph 的串接程序。

## 參考資料

- [Trustcall 官方專案](https://github.com/hinthornw/trustcall)：結構化抽取與既有文件更新。
- [Trustcall `create_extractor` 與回傳資料處理原始碼](https://github.com/hinthornw/trustcall/blob/main/trustcall/_base.py)：操作開關、`existing` 與 `response_metadata`。本次另靜態查核專案安裝的 0.0.39 版本。
- [LangGraph Store 原始碼](https://github.com/langchain-ai/langgraph/blob/main/libs/checkpoint/langgraph/store/base/__init__.py)：文件 key、namespace、搜尋分頁及寫入介面。
- [Pydantic Fields](https://docs.pydantic.dev/latest/concepts/fields/)：欄位是否必填與預設值的區別。


# LLM-as-a-judge Evaluator


## 簡介

本章包含三個部分：

1. 如何使用 LangSmith SDK 上傳 Dataset Examples 至 LangSmith
2. 如何使用 openevals framework 建立 LLM-as-a-judge Evaluator
3. 如何將 LLM-as-a-judge Evaluator 包裝成 LangSmith Evaluator，並與 Evaluation Target 函數結合，執行實驗。


##  使用 SDK 上傳 Dataset Examples 至 LangSmith

主要參考: [How to create and manage datasets programmatically - Docs by LangChain](https://docs.langchain.com/langsmith/manage-datasets-programmatically)

### 目的與主要方法

使用程式動態的管理 Dataset, 例如建立 Dataset、上傳 Examples、刪除 Examples 等。

LangSmith SDK 提供了以下方法來建立 Dataset Examples:


- 批次建立：使用 `create_examples/createExamples` 方法，在單一請求中建立多個 Example。
- 單筆建立：使用 `create_example/createExample` 方法（方法名稱沒有 s），在單一請求中建立一個 Example。

API: [create_examples | langsmith](https://reference.langchain.com/python/langsmith/client/Client/create_examples)

### Example 的結構

Dataset 的 Examples 是一個 list。
List 中的一個元素為一個 Example

每個 Example 是一個 dict，包含三個主要欄位：
- `inputs`：一個 dict，用以表示輸入的多個欄位
- `outputs`：一個 dict，用以表示輸出的多個欄位
- `metadata`: 一個 dict，用以表示 Example 的額外資訊，例如案例編號、缺少的欄位名稱等。

```python
[
    {
        "inputs": {"question": "your question here"},
        "outputs": {"answer": "the ground truth answer here"},
        "metadata": {"your_key_1": "your_value_1", "your_key_2": "your_value_2, ..."}
    }, 
    {
        "inputs": {"question": "your question here"},
        "outputs": {"answer": "the ground truth answer here"},
        "metadata": {"your_key_1": "your_value_1", "your_key_2": "your_value_2, ..."}
    }
]
```

### 上傳程序

上傳至 LangSmith 的 Dataset的程序

1. 建立 list of Examples  
   - 在 metadata 中加入欄位說明此 example，例如: 案例編號
2. 建立 Smith 的 Client.
3. 使用 `client.create_dataset()`  建立一個 Dataset，以取得 `dataset_id`
   - 建立時，於 metadata 中加入對此 Dataset 的說明，例如此 Dataset 所屬的 agent name.
4. 使用 `client.create_examples(dataset_id, examples)` 上傳至指定的 Dataset。

Programming pattern:

```py
from langsmith import Client

# 建立資料集
examples = [
    { "inputs":{}, "outputs", "metadata":{}},...  # list of examples
    ]

# 建立與 LangSmith 的連線
client = Client()

# 建立 Dataset 時，指定名稱與說明
# metadata 可包含任何額外資訊，例如此 Dataset 所屬的 agent name.
dataset = client.create_dataset(
    name="your_dataset_name",
    description="your_dataset_description",
    metadata={"agent_name": "your_agent_name"}
)

# 上傳 Examples 至指定的 Dataset，以建立 Dataset Examples
# 這裡使用 `dataset.id` 取得 Dataset 的唯一識別碼
client.create_examples(
  dataset_id=dataset.id,
  examples=examples
)

```

## 範例: 為 langslice-pizza-agent 產生需要澄清的 Dataset Examples 並上傳至 LangSmith

### 訂單處理的必要欄位

分析訂單處理的必要欄位可以幫助我們設計「需要澄清的 Examples」，以測試 Agent 是否能正確地追問使用者缺少的資訊。

依照程式，完成一張披薩訂單最少需要：顧客姓名、取餐方式、披薩尺寸、餅皮，以及顧客確認下單；外送另需地址。

| 必要資訊 | 對應欄位／行為 | 說明 |
|---|---|---|
| 顧客姓名 | `customer_name` | 建立訂單時必填 |
| 取餐方式 | `order_type` | `pickup`（自取）或 `delivery`（外送） |
| 外送地址 | `address` | 僅外送必填 |
| 披薩尺寸 | `size` | `small`、`medium`、`large` |
| 餅皮 | `crust` | 必須是菜單提供、且支援該尺寸的餅皮 |
| 確認下單的意思 | 例如「就這些，請下單」 | Agent 才呼叫 `confirm_order` 完成訂單 |


### 需要澄清的 Examples 

```py
pizza_order_follow_up = [
  {
    "inputs": {
      "question": "我要自取一個小尺寸、手拋餅皮的原味起司 Pizza，就這些，請幫我下單。"
    },
    "outputs": {
      "answer": "請問訂單要登記什麼名字？",
      "requires_followup": True
    },
    "metadata": {
      "case_id": "PIZZA_FOLLOWUP_001",
      "missing_field": "customer_name"
    }
  }, ...
```

Examples 中的 `metadata` 的 `missing_field` 欄位，說明此案例缺少的必要欄位. 



### 不需澄清的 Examples

```py
pizza_order_normal = [
  {
    "inputs": {
      "question": "我叫小陳，要自取一個小尺寸、手拋餅皮的原味起司 Pizza，就這些，請幫我下單。"
    },
    "outputs": {
      "answer": "已確認您的訂單，小陳：一個小尺寸、手拋餅皮的原味起司 Pizza，自取，預計 15–20 分鐘後可取餐。",
      "requires_followup": False
    },
    "metadata": {
      "case_id": "PIZZA_NO_FOLLOWUP_001",
      "requires_followup": False
    }
  }, ...
```

### 上傳至 LangSmith

```py
from langsmith import Client
from dotenv import load_dotenv

def upload_dataset():

    # Note: 相同的 dataset name 不能重覆上傳，否則會產生例外:
    # langsmith.utils.LangSmithConflictError:
    # Conflict for /datasets. HTTPError('409 Client Error: Conflict for url: https://api.smith.langchain.com/datasets',
    # '{"detail":"Dataset with this name already exists."}')

    # Combine multiple examples
    examples = pizza_order_follow_up[0:2] + pizza_order_normal[0:2]
    dataset_name = "pizza_order_followup"
    client = Client()

    dataset = client.create_dataset(dataset_name,
                                    description="測試 Pizza follow up 功能 ")
    # Create examples
    response = client.create_examples(dataset_id=dataset.id,
                           examples=examples)

    print(f"成功上傳：{response['count']} 筆")
    print(f"Example IDs：{response['example_ids']}")
    print(f"資料版本時間：{response.get('as_of')}")


if __name__ == "__main__":
    load_dotenv(verbose=True)
    upload_dataset()
```


## LLM-as-a-judge Evaluator - 使用 openevals framework

### openevals framework

使用 openevals framework  [GitHub - langchain-ai/openevals: Readymade evaluators for your LLM apps](https://github.com/langchain-ai/openevals#llm-as-judge)

安裝套件至 project 的 virtual env:

```bash
uv add openevals
```


基本使用方式:
- 可直接使用 openevals.prompts 中的 prompt
- 使用 "provider:model" 的 model name，例如 "openai:gpt-5.6-sol" 指定 model. Google LLM model example: `google_genai:gemini-3.5-flash-lite`

```py
from openevals.llm import create_llm_as_judge
from openevals.prompts import CORRECTNESS_PROMPT

correctness_evaluator = create_llm_as_judge(
    prompt=CORRECTNESS_PROMPT,
    model="openai:gpt-5.6-sol",
)
```

openevals framework 提供的 prompts 參考 [Prebuilt prompts | GitHub - langchain-ai/openevals: Readymade evaluators for your LLM apps](https://github.com/langchain-ai/openevals#prebuilt-prompts)


### 自訂Prompt

自訂樣版使用  conventional names (inputs, outputs, and reference_outputs) as prompt variables, 也可以加入自己的 prompt variables.

```py
MY_CUSTOM_PROMPT = """
Use the following context to help you evaluate for hallucinations in the output:

<context>
{context}
</context>

<input>
{inputs}
</input>

<output>
{outputs}
</output>
"""
```

建立 LLM Judge 時將 `prompt=MY_CUSTOM_PROMPT` 傳入即可:

```py
from openevals.llm import create_llm_as_judge

your_judge = create_llm_as_judge(
    prompt=MY_CUSTOM_PROMPT,
    model="openai:gpt-5.6-sol",
)
```

### 範例: 判斷是否進行追問

自訂 Prompt，判斷 Agent 的回答是否包含向使用者追問的內容, 並比對參考答案。

在 Prompt 中，使用 `{inputs}`、`{outputs}`、`{referenced_outputs}` 變數，分別對應呼叫 Judge 時傳入的 `inputs`、`outputs`、`referenced_outputs` 參數。

```py
CUSTOM_PROMPT = """
你是評分員，請判斷 Agent 的回答是否包含向使用者追問的內容, 並比對參考答案。
參考答案是此問題是否應該要追問使用者。若是該追問，參考答案為 True，否則為 False。

使用者輸入：
{inputs}

Agent 輸出（若為字典，請評估 outputs 欄位）：
{outputs}

參考答案：
{referenced_outputs}

先判斷是否有追問使用者的內容？請依照以下規則評分：
- True：回答中至少有一處要求使用者補充資訊、做出選擇或確認。
  - 例如詢問訂單姓名、自取或外送、Pizza 尺寸、餅皮、配餐種類或外送地址。
  「請提供外送地址」即使沒有問號，也算追問。
  - 即使回答先確認訂單，只要後面仍要求使用者回覆，就給 True。
  - 請依語意判斷，不要只看問號

- False：回答沒有要求使用者回覆，例如僅確認訂單、重述餐點或告知取餐時間。
  「已確認您的訂單」不算要求使用者確認；單純引用問題或描述缺少資訊也不算追問。

之後，比對你的判斷結果與參考答案的 requires_followup 欄位是否一致，並給出二元結果(True/False)。
以繁體中文簡短說明判斷依據
"""
```

建立 Judge 時將 `prompt=CUSTOM_PROMPT` 傳入即可:

```py
from openevals.llm import create_llm_as_judge
# Use the default output: True/False
followup_judge = create_llm_as_judge(
    prompt=CUSTOM_PROMPT,
    model="openai:gpt-5.6-sol",)
```

建立 Judge 後，呼叫 `followup_judge()` 傳入 inputs, outputs, referenced_outputs 可以得到評分結果。

```py
# Test the judge with a sample input and output
response = followup_judge(
    inputs="我要自取一個小尺寸、手拋餅皮的原味起司 Pizza，就這些，請幫我下單。",
    outputs="請問訂單要登記什麼名字？", # Agent's output
    referenced_outputs=True
)

str(response)
```

Judge 的回傳結果是 dict，包含 key, score, comment, metadata 四個欄位。


```py
{'key': 'score', 'score': True, 'comment': 'Agent 詢問「訂單要登記什麼名字」，明確要求使用者補充訂單姓名，屬於追問。此判斷為 True，與參考答案 True 一致。Thus, the score should be: True.', 'metadata': None}
```


### 自訂輸出數值

`create_llm_as_judge()` 預設輸出的 score 是布林值（bool）：
- True：符合提示詞中的評估標準。
- False：不符合評估標準。

呼叫評估器後，回傳的結果是 dict，例如：

```py
{
    "key": "score",
    "score": True,
    "comment": "回答有針對缺少的資訊提出追問。"
}
```

其中 `comment` 是評份的理由。

若要改變分數類型，可設定以下參數：

| 參數 | `score` 的類型／範圍 |
|---|---|
| `continuous=True` | 0～1 之間的浮點數 |
| `choices=[1, 2, 3, 4, 5]` | 指定選項中的數值 |

這兩個參數是互斥的，不能同時使用。


例如要輸出 1～5 的整數分數，可設定 `choices=[1, 2, 3, 4, 5]`，

```py
from openevals.llm import create_llm_as_judge

followup_judge = create_llm_as_judge(
    prompt=MY_CUSTOM_PROMPT,
    model="openai:gpt-5.6-sol",
    choices=[1, 2, 3, 4, 5]
)
```


## 將 Judge 包裝成 Evaluator

要將 Judge 包裝成 Evaluator，以便取 LangSmith 注入的 inputs, outputs, reference_outputs, 或者 `run:Run` 及 `example:Example` 中的欄位。

例如: example 的 shape 如下:

```py
 {
    "inputs": {
      "question": "我要自取一個小尺寸、手拋餅皮的原味起司 Pizza，就這些，請幫我下單。"
    },
    "outputs": {
      "answer": "請問訂單要登記什麼名字？",
      "requires_followup": True
    },
    "metadata": {
      "case_id": "PIZZA_FOLLOWUP_001",
      "missing_field": "customer_name"
    }
  }
```

LangSmith 注入的 inputs 為:
```py
{
    "question": "我要自取一個小尺寸、手拋餅皮的原味起司 Pizza，就這些，請幫我下單。"
}
```

注入的 outputs 為:
```py
{
    "answer": "請問訂單要登記什麼名字？",
    "requires_followup": True
}
```

必須使用 `inputs['question']` 及 `outputs['answer']` 取出 question 與 answer 的內容，並傳給 Judge。

所以要將 Judge 包裝成 Evaluator，接收 inputs, outputs, reference_outputs，並回傳評分結果。

在 Evaluator Function 中，取出上述的欄位，並呼叫 Judge，最後回傳評分結果。

程式碼的樣態如下:

```py
def custom_evaluator(inputs: dict, outputs: dict, reference_outputs: dict) -> dict:
    """取出評分所需的欄位，交給 Judge，並回傳評分結果。"""
    # 依 Dataset 與 Evaluation Target 的輸出結構，替換下列欄位名稱。
    input_value = inputs["input_field"]
    output_value = outputs["output_field"]
    reference_value = reference_outputs["reference_field"]

    judge_result = your_judge(
        inputs=input_value,
        outputs=output_value,
        referenced_outputs=reference_value,
    )

    return judge_result
```

`your_judge` 是前面建立的 Judge。`input_field` 是 Dataset 的輸入欄位，`output_field` 是 Evaluation Target 回傳的欄位，`reference_field` 是 Dataset 的參考答案欄位。使用時，將這三個欄位名稱換成實際名稱。

此處的 `referenced_outputs` 對應前面自訂 Prompt 的 `{referenced_outputs}` 變數；Evaluator 接收的 `reference_outputs` 則是 LangSmith 傳入的參考答案字典。

### 範例: 包裝 followup_judge 成為 followup_evaluator

程式碼如下：

```py
def followup_evaluator(inputs: dict, outputs: dict, reference_outputs: dict) -> dict:
    """
    接收 inputs, outputs, referenced_outputs, 並回傳評分結果。
    參考 [[langgraph-agent/upload_dataset_sdk.py]] 中的 Example shape，

    referenced_outputs 的 shape 為 包含 answer:str 及 requires_followup:boolean 兩個欄位的字典。

    :param inputs: 使用者輸入
    :param outputs: Agent 的輸出
    :param referenced_outputs: 參考答案
    :return: 評分結果
    """

    # Call the jugde with the inputs and outputs
    judge_result = followup_judge(
        inputs=inputs['question'],
        outputs=outputs['response'],
        referenced_outputs=reference_outputs['requires_followup']
    ) # agent's output

    return judge_result
```

## 定義 Evaluation Target 函數

實驗會執行指定的 Evaluation Target 函數
在 Evaluation Target 函數中，我們會執行 Agent 產生 Response. 

LangSmith 會將 Example 的 inputs 傳給 Evaluation Target 函數. 
- `inputs` 的 shape 是你在 Dataset 中定義的 shape。

執行 Agent 的方式就是呼叫 `agent.invoke()` 

呼叫時傳入:
- `messages`：代表初始的對話歷史的 list of messages
- `config`：包含 thread_id 的字典，使每個 Example 有自己的 thread_id，方便追蹤每個 Example 的執行過程。


函數的回傳值是字典，字典內的鍵值是後續的 Evaluator 會使用的欄位名稱。

Evaluation Target 的程式樣版如下:

```py
import uuid
from langchain_core.messages import HumanMessage
from agent import your_agent


def evaluation_target(inputs: dict) -> dict:
    """接收 Dataset 輸入，執行 Agent，並回傳 Evaluator 所需的輸出。"""
    # 1. 取出 Dataset 的輸入欄位，建立初始對話歷史。
    history = [HumanMessage(content=inputs["input_field"])]
    thread_id = f"eval-{uuid.uuid4()}"

    # 2. 執行 Agent，為此筆 Example 指定獨立的 thread_id。
    result = your_agent.invoke(
        {"messages": history},
        config={"configurable": {"thread_id": thread_id}},
    )

    # 3. 取出最後一則訊息，整理成 Evaluator 會讀取的輸出欄位。
    final_response = (
        result["messages"][-1].content
        if result["messages"]
        else "Exception: No output from agent."
    )
    return {"output_field": final_response}
```

使用時，將 `your_agent` 換成實際的 Agent，並調整匯入來源。`input_field` 對應 Dataset 的輸入欄位；`output_field` 對應 Evaluator 從 `outputs` 讀取的欄位。若 Agent 需要預設的開場訊息，可將它放在 `history` 的使用者訊息之前。

### 範例: 定義 evaluation_target() 函數，執行 pizza_agent 並回傳 outputs


回傳 `{"response": final_response}`，因為 Evaluator 使用 `response` 欄位去 `outputs` 讀取 Agent 的回答, 參考前面的 `followup_evaluator()` 函數。

```py
import uuid
from langchain_core.messages import AIMessage, HumanMessage
from agent import pizza_agent

def evaluation_target(inputs: dict) -> dict:
    """
    接收 inputs, 執行 Agent, 產生 outputs, 並回傳給 evaluator 進行評分。
    outputs 的 shape 為 包含 response:str 的字典。

    :param inputs: 使用者輸入, 其 shape 參考 [[langgraph-agent/upload_dataset_sdk.py]] 中的 Example shape
    :return: Agent 的輸出, 要含有 response:str 欄位, 因為 evaluator 會使用 outputs['response'] 來進行評分

    """
    history = [AIMessage(content="您好，歡迎光臨！請問您想要點什麼餐點呢？")]
    thread_id = f"eval-{uuid.uuid4()}"

    # 產生 Initital State for the agent (Initial conversation history)
    history.append(HumanMessage(content=inputs['question']))

    # Run the agent with the inputs and history
    result = pizza_agent.invoke(
        {"messages": history},
        config={"configurable": {"thread_id": thread_id}}
    )
    final_response = result["messages"][-1].content if result["messages"] else "Exception: No output from agent."

    return {"response": final_response}
```

### Evaluation Target, Evaluator, 與 Judge 間的資料流向

![](img/llm_judge_dict_flow.png)

## Run the experiment

在建立與 LangSmith 的連線後，使用 `client.evaluate()` 執行實驗。

### 建立與 LangSmith 的連線

用以下方式建立與 LangSmith 的連線：

```py
from langsmith import Client
client = Client()
```

執行實驗需要三個重要的參數：
- evaluation_target: 執行 Agent 的函數
- data: dataset id, dataset name, 或者 list of Examples
- evaluators: list of evaluators, 例如 [followup_evaluator]

若執行的結果不想上傳到 LangSmith，可設定 `upload_results=False`. 

程式的樣態如下：

```py
from langsmith import Client
client = Client()

eval_result = client.evaluate(
    evaluation_target=evaluation_target,
    data=dataset_id,  # or dataset_name, or list of Examples
    evaluators=[your_evaluator1, your_evaluator2, ...],
    upload_results=True,  # Set to False if you don't want to upload results to LangSmith
    metadata={""agent_name": "your_agent_name"} # 實驗所屬的 agent name
)
```

針對 Pizza Agent 的範例，程式碼如下：

```py
from langsmith import Client
client = Client()

# Run the evaluation

results = client.evaluate(
        evaluation_target,
        data=dataset_name,  # dataset_name 是先前上傳的 dataset 名稱
        evaluators=[followup_evaluator],
        experiment_prefix="followup-eval",
        metadata={"agent_name":"langslide-pizza-agent"}
    )
```

執行後回傳的 `eval_result` 的 shape 是 list of dict, 結構如下:

```
item: dict
├── run: RunTree                 # Agent 的執行紀錄
│   ├── id: UUID
│   ├── name: str                # "Target"
│   ├── run_type: str            # "chain"
│   └── dotted_order: str
│
├── example: Example             # 本次使用的測試資料
│   ├── id: UUID
│   ├── dataset_id: UUID
│   ├── inputs: dict | None      # 測試輸入
│   ├── outputs: dict | None     # 參考答案
│   └── metadata: dict | None
│
└── evaluation_results: dict
    └── results: list[EvaluationResult]
        └── [0]: EvaluationResult
            ├── key: str                 # "score"
            ├── score: bool              # True
            ├── value: None
            ├── metadata: None
            ├── comment: str             # 評分理由
            ├── correction: None
            ├── evaluator_info: dict     # {}
            ├── feedback_config: None
            ├── source_run_id: UUID
            ├── target_run_id: None
            └── extra: None
```

可依需求在 local terminal 中印出結果。

若是上傳至 LangSmith，則可在 LangSmith Studio 中查看每個 Example 的執行結果與評分。

![](img/26-Nov-14-14-23-09.png)


## 補充: SDK 完全客製程序

SDK 完全客製程序，參考 [How to define an LLM-as-a-judge evaluator - Docs by LangChain](https://docs.langchain.com/langsmith/llm-as-judge-sdk) 中的範例。

1. 將 model 用 wrapper 包裝成，使 LangSmith 也可以追蹤評審的過程
2. 定義 Evaluator Function
3. 使用 LangSmith SDK 中的 `evaluate()` 執行實驗

在設計 Evaluator Function 時，需提供:
1. instructions: 評審的指令，通常包含評分標準
2. Pydantic model: 做為 structured output 的 schema
3. input_output f-string: 含有 input, 及 output 的 f-string，作為評審的 prompt
```py
msg = f"Question: {inputs['question']}\nAnswer: {outputs['answer']}"
```
1. 呼叫 LLM 進行評審，並將結果轉換成 Pydantic model 的物件。
2. 回傳結果。
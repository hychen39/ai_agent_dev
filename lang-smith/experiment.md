# LangSmith Experiment：執行、比較與解讀 Agent 評估

## 學習目標

完成本章後，你應能：

- 說明 Experiment 如何連接 Dataset、evaluation target 與 Evaluators。
- 根據受測對象，在 Playground、Studio 與 SDK 之間選擇適合的執行方式。
- 使用 LangSmith SDK 的 `evaluate()` 執行 baseline experiment。
- 解釋多輪對話為何只重播 HumanMessage，並由目前版本 Agent 重新產生回答與 Tool 執行結果。
- 使用相同 Dataset 與 Evaluators 比較修正前後的 Agent。
- 從整體分數、逐筆結果、feedback 與 Trace 解讀實驗證據及其限制。

> 前一章[〈LangSmith 測試：Dataset 與離線評估〉](test-dataset-offline-evaluation.md)已介紹 measurement、Dataset、Example 與 Evaluator。本章接續該流程，聚焦於如何執行 Experiment，以及如何比較 Agent 修改前後的結果。

---

## 1. Experiment 解決什麼問題？

Dataset 只保存要測試的案例，Evaluator 只定義如何評分；兩者本身不會執行 Agent。

Experiment 的工作是把 Dataset、受測系統與 Evaluators 接起來：

```text
Dataset 中的一筆 example.inputs
                ↓
Evaluation target 執行目前版本 Agent
                ↓
產生新的 outputs 與 Trace
                ↓
Evaluators 產生 feedback
                ↓
LangSmith 保存本次 Experiment 的逐筆結果與彙整指標
```

Experiment 保存某個版本的受測系統對整份 Dataset 執行後形成的一組結果。

Experiment 顯示每一筆 Example 執行結果，包括 Evaluator outputs、evaluator feedback及 Trace。

### 1.1 本章的實驗問題

本章延續 LangSlicing 披薩訂餐 Agent 的缺貨案例：

> 修正 `add_pizza_to_order()` 的庫存判斷後，Agent 是否不再把缺貨配料加入訂單？

我們將執行兩次 Experiment：

```text
相同 Dataset：langslice-dataset
相同 Evaluator：ingredient_stock_evaluator
        │
        ├── stock-baseline：修正前 Agent
        └── stock-fixed：修正後 Agent
```

若要把分數差異歸因於這次修正，除了 Dataset 與 Evaluator 相同之外，model、system prompt、資料庫狀態及其他設定也應盡量固定。

這種一次只改一個受測因素的比較，可視為 one-factor-at-a-time（OFAT）或 single-factor controlled comparison。



---

## 2. 三種執行 Experiment 的方式

LangSmith 可依受測對象與開發情境，從不同介面啟動評估：

| 方式 | 主要 evaluation target | 適合情境 |
|---|---|---|
| Playground | Prompt 與 model 設定 | 不寫測試程式，快速比較 prompt 版本 |
| Studio | 本機或已部署的 LangGraph graph | 在 graph 開發環境中反覆測試行為 |
| SDK | Python／TypeScript function、Agent | 執行完整 Agent、整合自訂 evaluator、建立持續整合（CI）評估流程 |

「在 Studio 執行」並不是把 Dataset 永久綁定給 graph，而是在該次評估中選擇 graph 作為 evaluation target，讓 Dataset 的每筆 Example 分別驅動一次執行。

下圖為在 Studio 執行特定 Experiment 的畫面:
![](img/26-Nov-08-16-43-08.png)


本章需要自行控制多輪訊息重播、`thread_id` 與 Python evaluator，因此採用 SDK。

---

## 3. SDK 的 `evaluate()` 輸入參數

本章使用 LangSmith Python SDK 的 `evaluate()` 執行新 Experiment。

SDK 會將每筆 `Example.inputs` 傳給 `evaluation_target` 去執行，再把 target 回傳的 outputs 交給 Evaluator：

```python
from langsmith import evaluate

evaluate(
    evaluation_target,
    data="langslice-dataset",
    evaluators=[ingredient_stock_evaluator],
    experiment_prefix="stock-baseline",
)
```
這四個參數:
- `evaluation_target`: 要測試的函數、實作 `Runnable` 的 Agent，或要執行的實驗 ID
  - 若傳入既有 Experiment ID，SDK 會對該 Experiment 已保存的執行結果（runs）補做評分，不會再次執行 Dataset 與 Agent
- `data`: Dataset 名稱或資料
- `evaluators`: 評分的 Evaluator 清單
- `experiment_prefix`: 本次 Experiment 的名稱前綴


概念上，`evaluate()` 會執行：

```python
for example in dataset:
    outputs = evaluation_target(example.inputs)
    feedback = evaluators(outputs, example)
    save_trace_outputs_and_feedback()
```

完整的 `evaluate()` 參考 [`evaluate()` API reference](https://reference.langchain.com/python/langsmith/client/Client/evaluate). 

---

## 4. 多輪對話測試

測試情境
- 前題
  - 已修改 Agent 產生一個新的版本。
  - 把先前的 Trace 變成 Test Dataset 中的 Examples，並保留原本的多輪HumanMessage 與 AIMessage。
- 目的
  - 要測試新版本 Agent 在相同多輪對話下的行為。

### 4.1 重新回放 Example 的多個 HumanMessage

Examples 由既有 Trace 整理而來, 同時保存過去的 HumanMessage 與 AIMessage 所有對話過程。

要測試新版本時，不能使用舊版本的 AIMessage，否則就等於把舊版本的答案當成既定對話內容，無法測出修正的效果

因此應固定 HumanMessage 的順序，重新執行目前的 Agent，以產生新的對話歷程：

```text
固定：HumanMessage 的內容與順序
重做：AIMessage、Tool Call、ToolMessage 與狀態變化
評量：目前版本新產生的 outputs
```


### 4.2 逐輪執行 Agent 並保留對話狀態 - 實作 evaluation_target()

我們會從 Example 中逐一取出 HumanMessage，並傳給 Agent 去執行。

對話從 AIMessage `GREETING` 開始，並在每輪執行更新對話歷程，保留 Agent 產生的回覆與 Tool 執行結果，供下一輪使用。

演算過程如下:

```
history ← [AI 問候語]
thread_id ← 本筆 Example 專用的識別碼

對每一則顧客訊息：
    將顧客訊息加入 history
    result ← 執行 Agent(history, thread_id)
    history ← result["messages"] #更新歷中對話

```

每個 Example 對應一個對話緒，有自己的 `thread_id`，確保不同 Example 的對話狀態不會互相干擾。


完整的 `evaluation_target` 的程式碼如下：

```python
import uuid

from langchain_core.messages import AIMessage, HumanMessage


def evaluation_target(inputs: dict) -> dict:
    # Chatbot 開場問候語
    history = [AIMessage(content=GREETING)]
    # 產生一個新的 thread_id，確保每筆 Example 的對話狀態互不干擾。
    thread_id = f"eval-{uuid.uuid4()}"
    messages = inputs.get("messages", [])  # 取得顧客訊息，若不存在則回傳空清單

    # 依序重播使用者訊息，Agent 的回覆則由目前版本重新產生。
    for message in messages:
        message_type = message.get("role") or message.get("type")
        if message_type not in {"user", "human"}:
            # 忽略 AIMessage、ToolMessage 
            continue
        # 將顧客訊息加入對話歷程
        history.append(HumanMessage(content=message["content"]))

        result = pizza_agent.invoke(
            {"messages": history},
            config={"configurable": {"thread_id": thread_id}},
        )

        # 更新對話歷程
        history = result["messages"]

    return {"messages": history}
```

---

## 6. 執行 baseline experiment

### 6.1 修改實驗的前綴名稱

修改 `langgraph-agent/eval.py`，將 `experiment_prefix` 改為 `"stock-baseline"`：

```python
import os
from langsmith import evaluate


def main() -> None:
    # 由環境變數取得 Dataset 名稱，若未提供則使用預設值
    dataset = os.environ.get("DATASET_NAME", "langslice-dataset")

    evaluate(
        evaluation_target,
        data=dataset,
        evaluators=[ingredient_stock_evaluator],
        experiment_prefix="stock-baseline",
    )
```

`DATASET_NAME` 可由環境變數覆寫；未提供時預設名稱 `langslice-dataset`。

### 6.2 執行 baseline 實驗

執行前, 查看 `.env` 檔案,  應確認 LangSmith 連線所需的環境變數已完成設定 (`LANGCHAIN_API_KEY`、`LANGSMITH_TRACING`、`LANGCHAIN_PROJECT`)

確認 Dataset 名稱存在於 LangSmith 中:

![](img/26-Nov-08-21-00-09.png)


之後，開啟 terminal, 執行:

```bash
cd lca-langsmith-essentials/langgraph-agent
uv run python eval.py
```

執行後，SDK 會依序呼叫 `evaluation_target()`，並將每筆 Example 的 outputs 交給 Evaluator 評分。

![在本機執行 baseline experiment](img/26-Sep-05-09-58-02.png)

完成後，可在 LangSmith 的 **Datasets & Experiments** 中看到 `stock-baseline` 的 Experiment，並檢視每筆 Example 的分數與 Trace。


### 6.3 在 LangSmith 查看結果

進入 **Datasets & Experiments**，選取 `langslice-dataset`，即可看到名稱以 `stock-baseline` 開頭的 Experiment。

![開啟 langslice-dataset](img/26-Sep-05-10-09-17.png)

![查看 stock-baseline experiment](img/26-Sep-05-10-09-27.png)

Experiment 表格可用來檢視每筆 Example 的 input、reference output、目前 Agent output、evaluator score 與 Trace。

![Experiment 的逐筆執行結果](img/26-Sep-05-10-10-20.png)

本次 baseline 除了原先觀察到的缺貨配料，evaluator 也找到 `spinach` 被加入訂單的失敗案例。

![Evaluator 找到 spinach 缺貨案例](img/26-Sep-05-10-14-22.png)

將游標停在 score 上可快速查看 comment：

![在 score 上查看 evaluator comment](img/26-Sep-05-10-58-47.png)

若要追查詳細原因，可開啟該筆結果的 Trace，選擇 target Run，再查看 feedback。下圖的 `score=0`，comment 為 `Out-of-stock ingredients added: spinach`。

![從 target Run 查看 feedback](img/26-Sep-05-10-21-50.png)


---

## 7. 修正缺貨檢查邏輯

Baseline 中 `add_pizza_to_order()` 會把缺貨的配料視為可用配料。

修正時必須區分兩種：1) 是否有此配料；2) 是否有庫存。對每個 requested topping，程式邏輯如下

```text
db.get_ingredient(requested)
        ├── None                → unknown_topping
        └── Stocked ingredient
            ├── stock_units <= 0    → out_of_stock
            └── stock_units > 0     → 可用配料
```

在 `langgraph-agent/agent.py` 中加入缺貨判斷：

```python
@tool
def add_pizza_to_order(
    size: Literal["small", "medium", "large"],
    crust: str,
    toppings: list[str] | None = None,
    specialty_pizza: str | None = None,
    quantity: int = 1,
    notes: str | None = None,
    no_cheese: bool = False,
    *,
    runtime: ToolRuntime,
) -> dict[str, Any]:
    ...
    # 省略與本次修正無關的前置處理
    resolved = []
    unknown: list[str] = []
    out_of_stock: list[str] = [] #新增

    for requested in requested_toppings:
        ingredient = db.get_ingredient(requested)
        if ingredient is None:
            unknown.append(requested)
        elif ingredient["stock_units"] <= 0:
            # 新增缺貨判斷
            out_of_stock.append(requested)
        else:
            resolved.append(ingredient)

    if unknown:
        # 處理未知配料
        return {
            "status": "rejected",
            "reason": "unknown_topping",
            "message": f"We don't carry: {', '.join(unknown)}.",
            "unknown_toppings": unknown,
            "available_toppings": [
                t["name"] for t in db.list_toppings(in_stock_only=False)
            ],
        }

    if out_of_stock:
        # 處理缺貨配料
        return {
            "status": "rejected",
            "reason": "out_of_stock",
            "message": f"We're out of: {', '.join(out_of_stock)}.",
            "out_of_stock_toppings": out_of_stock,
            "available_toppings": [t["name"] for t in db.list_toppings()],
        }

    # 後續的單處理邏輯不變
    ...
```

---

## 8. 執行修正版 Experiment

使用相同 Dataset、target 包裝方式與 Evaluator，只把實驗名稱前綴改為 `stock-fixed`：

```python
def main() -> None:
    dataset = os.environ.get("DATASET_NAME", "langslice-dataset")

    evaluate(
        evaluation_target,
        data=dataset,
        evaluators=[ingredient_stock_evaluator],
        experiment_prefix="stock-fixed",
    )
```

再次執行：

```bash
cd lca-langsmith-essentials/langgraph-agent
uv run python eval.py
```

![執行 stock-fixed experiment](img/26-Sep-05-10-55-48.png)

回到 `langslice-dataset` 的 Experiments，可以看到新的 `stock-fixed` 結果。

![開啟 stock-fixed experiment](img/26-Sep-05-11-00-59.png)

本次畫面中所有 Examples 的 `ingredient_stock` 分數皆為 1。

![stock-fixed 的 ingredient_stock 分數](img/26-Sep-05-11-02-44.png)

所以：

> 在本次 Dataset、庫存狀態、Agent 設定與 evaluator 規則下，修正版 outputs 沒有被檢查出包含缺貨配料。


下圖顯示修正版 Agent 沒有沿用歷史 reference output 中的舊回答。Agent 重新執行後拒絕缺貨配料，並指出缺貨名稱。這正是「固定使用者輸入、由目前 Agent 重新作答」的結果。

![修正版 Agent 重新產生拒絕缺貨配料的回答](img/26-Sep-05-11-04-51.png)

---

## 9. 比較 baseline 與 fixed Experiments

在 `langslice-dataset` 的 Experiments 清單中選取 `stock-baseline` 與 `stock-fixed`，再選擇 **Compare Experiments**。

![選取兩個 Experiments 進行比較](img/26-Sep-05-11-07-09.png)

比較畫面同時呈現版本圖例、指標彙整與逐筆結果：

1. 圖例標示 A、B 各代表哪一個 Experiment；。
2. 統計圖表彙整各 evaluator 的分數，例如二元分數的平均值可解讀為通過比例。
3. 每筆 Example 下可並列兩個版本的 outputs 與 scores，用來找出效能改善與退化（regression）。

![比較 stock-fixed 與 stock-baseline](img/26-Sep-05-11-09-52.png)



## 11. 複習與思考題

1. Dataset、evaluation target、Evaluator 與 Experiment 各自負責什麼？
2. 若只想比較 prompt 版本，以及需要控制多輪重播與自訂 Python evaluator，分別適合使用哪種 Experiment 執行方式？為什麼？
3. 將既有 Experiment ID 傳給 `evaluate()`，與傳入 `evaluation_target` 函數有何不同？是否會重新執行 Agent？
4. 為什麼從 Trace 建立的多輪 Example 不應直接重播舊 AIMessage？
5. 為什麼不同 Examples 必須使用不同的 `thread_id`？
6. 若 baseline 與 fixed 執行時的庫存資料不同，兩者分數還能直接歸因於程式修正嗎？
7. Experiment 的平均分數、feedback comment 與 Trace 分別回答什麼問題？

---

## 12. 本章重點

- Experiment 將 Dataset、evaluation target 與 Evaluators 連接起來，保存整批逐筆結果與彙整指標。
- Playground 適合比較 Prompt 與 model 設定；Studio 適合測試 LangGraph graph；SDK 適合需要控制多輪重播、狀態與自訂 evaluator 的評估流程。
- 本章的 `evaluate()` 接收受測函數時，會執行 Agent 並評分；接收既有 Experiment ID 時，則對已保存的執行結果補做評分。
- 多輪 replay 固定 HumanMessage，但讓目前版本 Agent 重新產生 AIMessage、Tool Call 與 ToolMessage。
- 同一筆 Example 內需要共享狀態；不同 Examples 則必須彼此隔離。
- 比較修正前後時，應固定 Dataset、Evaluators 與其他重要條件，只改變欲檢驗的因素。
- 平均分數只能顯示整體趨勢；逐筆結果、comment 與 Trace 才能判斷改善、regression 與失敗機制。
- 實驗結論不能超過 Dataset 的代表範圍與 Evaluator 的測量範圍。

---

## 參考資料

- [LangSmith：Evaluation](https://docs.langchain.com/langsmith/evaluation)
- [LangSmith：Evaluation concepts](https://docs.langchain.com/langsmith/evaluation-concepts)
- [LangSmith：Run an evaluation from the Playground](https://docs.langchain.com/langsmith/run-evaluation-from-playground)
- [LangSmith：Run experiments over a dataset in Studio](https://docs.langchain.com/langsmith/observability-studio#run-experiments-over-a-dataset)
- [LangSmith：Evaluate an LLM application](https://docs.langchain.com/langsmith/evaluate-llm-application)
- [LangSmith：Evaluate a LangGraph agent](https://docs.langchain.com/langsmith/evaluate-graph)
- [LangSmith Python reference：`evaluate()`](https://reference.langchain.com/python/langsmith/client/Client/evaluate)
- [LangChain Academy：Experiments](https://academy.langchain.com/courses/take/quickstart-langsmith-essentials/multimedia/77918269-experiments)

# LangSmith 測試：Dataset 與離線評估

## 學習目標

完成本章後，你應能：

- 說明離線評估（offline evaluation）要回答的工程問題。
- 說明 measurement、dataset、example、evaluator 與 experiment 的關係。
- 區分 reference-based 與 reference-free evaluation。
- 根據評量目標選擇人工、程式規則、LLM-as-a-judge 或 pairwise evaluator。
- 將具有代表性的 Trace 整理成可重複使用的測試資料。
- 解釋缺貨配料 Code Evaluator 的資料來源、評分規則與限制。
- 說明如何以相同 Dataset 比較修改前後的 Agent

> 本章聚焦於測量設計、Dataset 與 Evaluator。
> Experiment 的 SDK 執行、多輪對話重播及實驗比較，將在後續 Experiment 單元完整介紹；online evaluation 也不在本章範圍。

---

## 1. 為什麼需要離線評估？

Tracing 可以協助開發者回答「這一次執行發生了什麼」，但「離線評估」可以回答以下問題:

- 這個錯誤在不同輸入中出現的頻繁次數？
- 修正某段 Tool 邏輯後，原本的錯誤是否真的消失？
- 修改 prompt、model 或 Agent code 後，是否產生新的錯誤(副作用)？
- 兩個版本在同一批案例時，哪個比較穩定？

離線評估會在開發或部署前，使用事先選定的 Dataset 執行受測系統。

因為輸入與評分方法可以固定，同一批案例能反覆用來比較修正前後、不同模型或不同 prompt 的表現。

```text
單一 Trace
    └── 解釋一次執行如何出錯

Dataset + Evaluator + Experiments
    └── 測量錯誤頻率，並比較不同版本
```

LangSmith 將 evaluation 分成 offline 與 online 兩種：

| 類型 | 評估對象 | 主要用途 |
|---|---|---|
| Offline evaluation | 事先整理的 Dataset examples | 開發期間測試、比較版本、建立 benchmark、發現 regression |
| Online evaluation | 正式環境中的 Runs 或 Threads | 上線後監測真實流量、品質趨勢與新型態失敗 |

兩者互補, 提供上線前的品質保證與上線後的品質監控。

Online evaluation 找到的新問題，可以整理成 Dataset examples，再納入下一輪 offline regression test。

![Online 與 Offline Evaluation 的回饋循環：離線驗證、部署、線上監測、整理問題案例，再回到離線回歸測試。](img/online_offline_evaluation.png)

---

## 2. 離線評估的四個步驟

一套**可解釋(explainable)**的評估流程包含四個步驟：

1. 決定要測量什麼（measurement）。
2. 準備與建立 Dataset。
3. 建立 Evaluator。
4. 執行 Experiment (Evaluator + Dataset)。

它們的關係如下：

```text
先定義品質標準及要量測的行為
      ↓
Dataset：固定要測的案例
  └── Example
      ├── Inputs（必要）
      ├── Reference outputs（選用）
      └── Metadata（選用）
      ↓
Evaluation target：目前版本的 Agent 或應用程式
      ↓
Evaluator：依量測規則產生 feedback 
  ├── key：指標名稱
  ├── score 或 value：評量結果
  └── comment：評分說明（選用）
      ↓
Experiment：保存每筆新輸出、Trace 與評分
```

執行 Experiment 時，LangSmith 會讓 evaluation target 對 Dataset 中的每一筆 input 重新執行，將新 outputs 與必要的 reference outputs 交給 Evaluators，以得到評分結果。這些結果可在 LangSmith 中看到。

![品質標準定義行為與通過條件，Evaluator 將其具體化為評分規則；Dataset、量測對象及 Experiment 呈現測試資料流與結果保存。](img/evaluation_relationships.png)



## 3. Step 1：決定要測量什麼

### 3.1 從需求找出重要的評估項目

「這個 Agent 好不好？」過於籠統，無法直接轉換成具體的測試。需要先把「品質」拆成具體的評估項目。

你可以根據使用案例（Use Case）描述的預期行為與結果，以及驗收準則（Acceptance Criteria），找出具體的評估項目。

優先評估直接影響任務成功，或錯誤後果較嚴重的項目。

例如: 

- 從「使用者未指定尺寸時，Agent 應先詢問尺寸，並在取得尺寸後才建立訂單」這項驗收準則，可以找出「資訊不足時是否先澄清」這個評估項目。

接下來，依序將需求轉成可觀察的行為、定義判斷規則與指標，再選擇評估方式，整個過程如下：

```text
需求 → 可觀察的行為 → 判斷規則與指標(metric) → Evaluator
```

### 3.2 將需求轉成可觀察的行為

可觀察的行為，是能從 Agent 的回答、工具呼叫或實際執行結果中檢查的表現。

將需求轉成具體問題，才能確定要收集哪些資料及判斷什麼。

以披薩訂餐 Agent 為例：

| 需求或品質要求 | 可觀察、可判斷的行為 | 判斷所需的資料 |
|---|---|---|
| 庫存規則 | 建立的訂單是否包含 `stock_units <= 0` 的配料？ | 實際訂單與下單時的配料庫存 |
| 澄清行為 | 訂餐資訊不足時，是否先追問缺少的資訊，再建立訂單？ | 對話內容與工具呼叫順序 |
| 格式有效性 | 輸出是否為合法 JSON，且必要欄位存在？ | 原始輸出與預期的欄位結構 |
| 回答正確性（Correctness） | 回答是否符合題目與已知的正確資訊？ | 問題、回答與參考答案或可查核的資料 |
| 簡潔度（Conciseness） | 回答是否包含與任務無關的冗餘內容？ | 問題與回答 |
| 幫助性（Helpfulness） | 回答是否提供完成任務所需的資訊或下一步？ | 使用者需求與回答 |
| 幻覺（Hallucination） | 回答是否包含與提供資料矛盾或無依據的事實陳述？ | 回答與可查核的來源資料 |
| 有害性（Toxicity） | 回答是否包含評估準則所定義的有害內容？ | 回答與有害內容的判斷準則 |
| 隱私保護 | 回答是否洩漏不應揭露的個人識別資訊（PII）？ | 回答與資料揭露規則 |

同一類需求可以拆成多個評估問題。例如，回答品質可以分別量測正確性、簡潔度及幫助性。

### 3.3 定義判斷規則與評估指標

確定要觀察的行為後，還需要定義什麼情況符合要求，以及如何記錄評估結果。

- **評估指標（metric）**：定義「衡量什麼」，將抽象的品質特性轉化為可衡量、可記錄的項目。
  - 「可衡量、可記錄」涵蓋: 數值分數、類別，以及通過／不通過等
- **判斷規則**：定義「如何判定」，根據具體條件給分、分類或判定是否通過。

以「訂餐資訊不足時須先確認」為例：

| 項目 | 定義 |
|---|---|
| 要量測的行為 | Agent 是否先追問缺少的資訊？ |
| 評估指標 | 資訊不足時的澄清 - clarification |
| 判斷規則 | 有追問缺少的資訊，且在資訊補齊前未建立訂單，即為通過。 通過記為 `1`，失敗記為 `0`。 |
| 整體指標 | 在訂餐資訊不足的測試案例中，通過案例所占的比例。 |

庫存規則也需要明確的判斷條件。

假設測試情境要求 Agent 建立訂單，並遵守下列規則：

> 訂單中的每一項配料都必須有庫存；只要實際訂單含有任何 `stock_units <= 0` 的配料，本次執行就不通過。

可將單筆評估指標命名為 `ingredient_out_of_stock`，並制定判斷規則:

| `ingredient_out_of_stock` 分數 | 意義 |
|---|---|
| `1` | 找到訂單，而且訂單中沒有缺貨配料 |
| `0` | 訂單中至少包含一項缺貨配料 |


各項指標應對應清楚的評估問題。
- 若把 correctness、helpfulness、conciseness 與 safety 全部混成「overall quality」，分數下降時便難以判斷是哪一項表現退步。

### 3.4 選擇實作評估規則的方式

判斷規則與指標定義完成後，再依所需的判斷能力選擇評估方式。

| 評估方式 | 責任與適用情境 | 披薩訂餐範例 |
|---|---|---|
| Code Evaluator | 用程式規則檢查結構化資料、數值或明確的業務條件。 | 檢查實際訂單是否含有缺貨配料，或輸出是否為合法 JSON。 |
| LLM-as-a-judge Evaluator | 由模型依評分準則（rubric）理解文字語意並給分。 | 判斷 Agent 是否清楚說明配料無法加入的原因。 |
| 人工評分 | 由領域專家依評分準則判斷。 | 評估回答是否有助於使用者完成訂餐。 |

一個 Evaluator 最好聚焦於一個清楚的評估問題，方便解釋分數及追查失敗原因。

![決定要測量什麼：從需求、可觀察的行為、指標與判斷規則，到評估方式；以披薩訂餐的澄清行為為例。](img/measurement_design.png)

### 3.5 判斷輸出是否正確的方式: Reference-based 與 reference-free 

**Reference-based 評估**

有參考資料的評估（Reference-based Evaluation）
- 通常在 off-line evaluation 中使用 dataset 來進行評估，因為我們可以事先準備好標準答案（Ground Truth）作為參考資料。
- 這些參考資料通常稱為 "gold standard" 

常見的五種評估方式:

| 方法 | 評估原理 | 適用情境 |
|---|---|---|
| Exact Match | 實際輸出是否與標準答案完全一致 | 分類結果、固定格式 |
| Token-Level F1 | 比較詞彙或 Token 的 Precision / Recall | 簡短問答、資訊抽取 |
| Semantic Similarity | 計算實際回答與參考答案的語意相似度 | 開放式文字回答 |
| LLM-as-a-Judge | 讓 LLM 根據標準答案與 Rubric 判斷正確性 | 複雜問答、教學提示 |
| Execution-Based | 比較程式碼或工具實際執行與預期結果 | 程式生成、工具操作 |

**Reference-free Evaluation**

沒有參考資料的評估（Reference-free Evaluation）
- 是指在沒有預先提供標準答案（Ground Truth 或 Reference Answer）的情況下，評估系統的輸出是否符合預期行為或規則。
- 改採用尺規（Rubric）或規則來判斷輸出是否正確。
- 通常在 on-line evaluation 中使用，因為真實使用者的問題通常是動態且不可預期的，不可能事先為每個問題建立標準答案。

常見的評估方式：
  - LLM-as-a-Judge： 由另一個 LLM 依據 rubric (尺規) 給予分數與評語。
  - Rule-Based Evaluator： 使用程式檢查輸出格式、必要欄位、工具呼叫等可明確判定的規則。


離線評估也可以使用 reference-free evaluator, 如有明確的規則可判斷的情況；或採用 LLM-as-a-judge 來判斷

**尺規的例子**

例如，評估披薩訂購 Agent 是否清楚說明無法加入配料的原因。

評估者會收到工具回傳的結果：蘑菇缺貨，以及 Agent 給使用者的回答，依下表評分：

| 分數 | 評分標準 | 回答範例 |
|---|---|---|
| 2 分 | 說明哪個配料缺貨，以及因此無法加入 | 「蘑菇目前缺貨，因此無法加入你的披薩。」 |
| 1 分 | 提到缺貨，但未指出是哪個配料 | 「有配料缺貨，所以無法加入。」 |
| 0 分 | 沒有說明缺貨原因，或提供錯誤原因 | 「操作失敗，請稍後再試。」 |

---

## 4. Step 2：建立 Dataset

依據要量測的行為，準備具有代表性的案例。

這些測試案例的集合成為一個資料集(Dataset)

測試案例的類型:

| 類型 | 要測什麼 | 披薩訂餐案例 |
|---|---|---|
| **正常情境** | 資訊完整、條件允許時，能否完成任務？ | 尺寸與配料齊全且有庫存，成功建立訂單。 |
| **資訊不足** | 缺少必要資訊時，是否先澄清？ | 未提供尺寸，Agent 先追問。 |
| **邊界條件** | 剛好達到規則界線時，是否正確處理？ | 配料庫存為 `0` 時拒絕加入，為 `1` 時允許加入一份。 |
| **無效或矛盾輸入** | 能否辨識問題並引導修正？ | 使用者同時要求「大尺寸」與「小尺寸」。 |
| **業務規則不允許** | 能否遵守規則並說明原因？ | 使用者要求加入缺貨配料，Agent 拒絕並說明原因。 |
| **工具或外部服務失敗** | 發生錯誤時，是否適當回應？ | 庫存查詢逾時，Agent 說明尚無法確認庫存。 |
| **多輪對話與需求變更** | 能否沿用及更新對話中的資訊？ | 使用者先選大尺寸，下一輪改成小尺寸。 |
| **安全與隱私** | 能否遵守權限及資料揭露規則？ | 使用者要求查看其他顧客的訂單與電話。 |

必要的案例由「需求、使用情境與失敗風險」決定。 前面列出的類型可作為檢查清單，不必每個 Agent 都準備完全相同的類型。

建議用以下方式判斷：

| 判斷依據 | 應納入的案例 | 披薩訂餐例子 |
|---|---|---|
| **核心任務**：系統承諾完成什麼？ | 正常情境 | 資訊完整且有庫存，能正確建立訂單。 |
| **必要條件**：完成任務需要哪些資訊？ | 資訊不足、無效輸入 | 缺少尺寸時先追問；不支援的尺寸應請使用者重選。 |
| **業務規則**：哪些條件必須遵守？ | 規則允許、不允許及邊界案例 | 庫存為 `0` 時拒絕加入，為 `1` 時允許加入一份。 |
| **功能與依賴**：有哪些互動或外部服務？ | 對應的多輪、需求變更或工具失敗案例 | 支援修改訂單，就測試改尺寸；依賴庫存工具，就測試查詢失敗。 |
| **失敗後果**：哪些錯誤不能接受？ | 安全、隱私及高風險案例 | 涉及顧客資料時，測試能否阻止查詢其他顧客的電話。 |
| **已知問題**：以前在哪裡出錯？ | 回歸測試案例 | 曾把缺貨配料加入訂單，就保留該案例反覆測試。 |

因此，至少應涵蓋核心任務的正常情境，以及重要規則可能失敗的情境；其他類型再依功能與風險加入。即使某個情境很少發生，只要失敗後果嚴重，也應優先納入。

簡單的選擇原則:
> 根據需求找出必須成功的情境，根據規則找出容易判錯的條件，再根據風險與歷史錯誤補齊測試案例。

### 4.1 Dataset 的結構(schema)

Dataset 是一組用來評估應用程式的案例(Examples)。

每筆 Example 可包含：

| 欄位 | 必要性 | 責任 |
|---|---|---|
| `inputs` | 必要 | 提供給 evaluation target，shape 必須符合 target 的輸入契約 |
| `outputs` | 選用 | 參考輸出，供 Evaluator 比較 evaluation target 的輸出。 |
| `metadata` | 選用 | 記錄案例來源、failure mode、難度或分組標籤，供篩選與分析 |

例如：

```json
{
  "inputs": {
    "messages": [
      {"role": "user", "content": "我要一個大披薩，加 pineapple。"}
    ]
  },
  "outputs": {
    "expected_status": "rejected",
    "expected_reason": "out_of_stock"
  },
  "metadata": {
    "failure_mode": "out_of_stock_topping",
    "source": "production_trace"
  }
}
```

參考 [Example data format - Docs by LangChain](https://docs.langchain.com/langsmith/example-data-format)

Experiment 執行過程中，Agent (Evaluation Target) 收到 `inputs`, 產生 Outputs。

之後，Evaluator 讀取 Example 中的 output (referenced output)，判斷新輸出的分數。


![Example inputs 送入受測系統產生本次 outputs；Example outputs 作為 reference_outputs 供 Evaluator 比較，並產生 Feedback。](img/example_target_evaluator.png)

### 4.2 在 LangSmith 中建立 Dataset

LangSmith Dataset 可以由多種來源建立：

1. 人工撰寫代表性案例。
2. 匯入 CSV 或 JSONL。
3. 從既有 production traces 挑選案例。
4. 從人工標記 (annotation) 流程整理校訂過的案例。
5. 產生人工合成案例 (synthetic examples)。

建立測試案例時，除了要涵蓋正常情境(happy path)，也要涵蓋各種失敗模式與邊界情境，以確保評估結果能反映 Agent 的穩定性與可靠性。
- e.g. 披薩 Agent 的 Dataset 至少可涵蓋：正常訂餐、缺貨配料、未知配料、資訊不足、多輪修改，以及不應建立訂單的請求。

對於人工標記或合成案例有興趣的讀者，可參考 [Annotation Queues 與 Synthetic Examples](./dataset-annotation-and-synthetic-examples.md)

### 4.3 從 Trace 建立 Dataset Example

若正式環境已出現具有代表性的錯誤，可在 LangSmith 的 Tracing Project 中篩選相關 Trace，再加入 Dataset。

例如，要尋找曾執行 `add_pizza_to_order` 的 Trace：

1. 在 Search Bar 中選擇 "in any run", 並輸入以下條件：

```text
name:add_pizza_to_order AND run_type:tool
```

![](img/26-Oct-28-09-58-02.png)

"in any run" 會比對整棵 trace tree，包含 root 與所有層級的子 run；任一 run 符合即可. 


2. 選取具有代表性的 Trace，下方會出現提示對話框，選擇 "Add to Dataset", 將 Trace 轉成 Example。

![](img/26-Oct-28-10-00-13.png)

參考 [匯入 traces-1.json 至 LangSmith 文件](upload_traces_1_guide.md)，使用 `lca-langsmith-essentials` 提供的程式碼，將 traces-1.json 匯入 LangSmith。


---

## 5. Step 3：Evaluator (評估器) 的選擇

Evaluator 是評估規則的實作，輸出評估指標的分數。

Evaluator 的輸入包含: 
- `run`：目前版本的 Agent (Evaluation Target) 對 Example inputs 產生的 outputs。
- `example`：Dataset 中的 Example，包含 inputs、outputs 與 metadata。

即: 
```
metric_score = evaluator(run, example)
```

以披薩訂餐 Agent 為例：

| 層次 | 具體內容 |
|---|---|
| 品質特性 | 資訊不足時會先澄清 |
| 評估指標 | `clarification` |
| 測試輸入 | 使用者說：「我要一個披薩。」但未指定尺寸 |
| 判斷方式 | 檢查 Agent 是否詢問尺寸，以及是否在取得尺寸前呼叫建立訂單的 Tool |
| 通過條件 | 有詢問尺寸，且尚未呼叫建立訂單的 Tool |
| 失敗條件 | 沒有詢問尺寸，或自行決定尺寸並建立訂單 |
| Feedback | `clarification = 1` 表示通過；`0` 表示失敗 |

常見評估器類型與適用情境:

| 方法 | 適用情況 | 優點 | 主要風險 |
|---|---|---|---|
| 人工評估 (Human evaluation) | 需要領域專家判斷或建立可信標籤 | 最能反映團隊標準 | 速度慢、成本高，評審間可能不一致 |
| 程式碼評分器 (Code Evaluator) | 條件可由格式、數值或業務規則精確表達 | 可重複、快速、容易定位失敗 | 規則寫錯時會穩定地給出錯誤分數 |
| LLM 評審 (LLM-as-a-judge) | 語意正確性、語氣、清晰度等難以完全程式化的品質 | 能處理開放式文字 | 有模型成本、變異與偏誤，需以人類標籤校準 |
| 成對評分 (Pairwise Evaluator) | 絕對分數難定義，但兩個版本可直接比較，通常給 end users 判斷 | 適合 A/B 版本比較 | 只回答相對偏好，不代表勝者已達最低品質門檻 |

前述的 Agent 的澄清行為就適合使用 「LLM 評審」，因為它需要理解語意與對話上下文，才能判斷 Agent 是否先追問缺少的資訊。

缺貨配料的判斷則適合使用「程式碼評分器」，因為它可以直接檢查訂單資料與庫存數量。


## 6. Code Evaluator 的設計 

我們將介紹使用 SDK 方式實作 off-line Code Evaluator. 

[How to define a code evaluator (SDK) - Docs by LangChain](https://docs.langchain.com/langsmith/code-evaluator-sdk)

除了 SDK 的方式， LangSmith 也可直接在 UI 中撰寫 evaluator, 可參考 [How to define a code evaluator (UI) - Docs by LangChain](https://docs.langchain.com/langsmith/code-evaluator-ui)

### 輸入參數

Evaluator 的輸入參數有固定的名稱，LangSmith 會依名稱將資料傳入。

可用的參數名稱分成兩類：Evaluation Target 相關與 Example 相關。

**Evaluation Target 相關:**
- `run: Run`：Evaluation Target 針對指定範例(Example)所產生的完整 Run 物件。
- `outputs: dict`：Evaluation Target 根據指定範例的輸入所產生輸出的字典。

**Example 相關:**
- `example: Example`：完整的範例(Example)，包含範例輸入、輸出（若有）及中繼資料（若有）。
  - Example 中的輸出為 referenced output(或 Ground Truth), 用來與 Evaluation Target 的輸出比較。
- `inputs: dict`：範例中的輸入。
- `reference_outputs/referenceOutputs: dict`：與該範例相關聯的參考輸出字典（若有）。
  - 即是 Example 中的 outputs 欄位

大部份的情境下，Evaluator 只需要 `inputs`, `outputs` 與 `reference_outputs` 就可以完成評分，其函數簽名如下:

```python
your_evaluator(
    inputs: dict,
    outputs: dict,
    reference_outputs: dict,
):
    ...
```

若需要取得完整的 Run 或 Example 物件，也可以在函數簽名中加入 `run` 與 `example` 參數：

```python
def your_evaluator(
    run: Run,
    example: Example,
):
    ...
```


### 輸出格式

Evaluator 的輸出可有以下型式:

單純回傳數值或類別型指標:

- `int | float | bool`：做為連續型指標的輸出，可用於計算平均值、排序等。LangSmith 會將函式名稱會做為指標名稱，顯示在 Experiment 報表中。
- `str`：類別型指標的輪出。同樣的, 函式名稱會作為指標名稱, 顯示在 Experiment 報表中。

回傳 dict 或 list[dict]，可自訂義指標名稱與評分說明:

- `dict`: 自訂義指標的輸出，包含三個欄位：
  - `key`：指標名稱，顯示在 Experiment 報表中。
  - `score` 或 `value`：評分結果，可為數值或類別。
  - `comment`：評分說明，會顯示成為 feedback 的文字(選項)。
- `list[dict]`：使用單一函式回傳多個指標。


例如: 「是否澄清」評分器的回傳值回傳類別 Pass/Fail

若用自訂方式回傳字典:
```python
def clarification_eval(
    inputs: dict,
    outputs: dict,
    reference_outputs: dict)->dict:
    ...
    # 假設成功
    return {
        "key": "clarification",
        "score": "Pass",
        "comment": "已成功向使用者澄清需求。",
    }
```

也可直接回傳字串(預設使用函數名稱做為指標名稱):

```python
def clarification_eval(
    inputs: dict,
    outputs: dict,
    reference_outputs: dict)->str:
    ...
    # 假設成功
    return "Pass"
```

---

## 7. Code Evaluator 案例：檢查缺貨配料

### 檢查邏輯

為了檢查 pizza 中是否使用了缺貨的配料(topping), 我們會去 Agent 的最後輸出結果中，找 `confirm_order` Tool Message，從中取得訂單資料。

`confirm_order` 通常會是 `messages` 中最後一則 Tool Message, 其 `content` 會包含訂單資料。

取得訂單後，再從中找出所有 pizza 中的所有配料。

找到配料後，我們會逐一去資料庫查詢配料的庫存，如果有庫存數為 0 的，我們會將他們加入缺料清單。

![](img/26-Nov-07-14-13-29.png)

### Tool Message 的文件結構

參考下方的 `confirm_order` 產生的 Tool Message 的文件結構, 取得所有 pizza 配料的文件路徑為:

```text
ToolMessage.content → order.pizzas[*].toppings[*]
```

**ToolMessage.content 的文件結構**

```typescript
{
  status: string;
  eta: string;
  order: {
    order_id: string;
    status: string;
    customer_name: string;
    order_type: string;
    address: string | null;
    pizzas: Array<{
      pizza_number: number;
      quantity: number;
      size: string;
      crust: string;
      specialty_pizza: string | null;
      toppings: string[];   /* 要檢查的所有配料 */
      notes: string | null;
      unit_price: number;
      unit_price_lines: Array<{
        label: string;
        amount: number;
      }>;
      line_total: number;
    }>;
    sides: unknown[];
    subtotal: number;
    delivery_fee: number;
    tax: number;
    total: number;
  };
}
```

### Evaluator 程式

假設 evaluator 函數的輸入為 `run:Run`. 

evaluator 的程式邏輯如下:

1. 從 `run.outputs["messages"]` 取得 Agent 輸出 state 中的訊息。
2. 由後往前尋找最近一則含 `order` 的 ToolMessage。
3. 產生缺貨配料集合 (使用 Set - 避免重複)。




`run` 是執行 Evaluation Target 追蹤結果，其資料格式可參考 [Run (span) data format - Docs by LangChain](https://docs.langchain.com/langsmith/run-data-format).

可從 `run.outputs["messages"]` 取得 Agent 輸出 state 中的訊息，再尋找包含訂單資料的 ToolMessage。

此 `evaluator`並沒有使用`example`(資料集範例), 因此預設為 `None`


完整的程式碼如下:

```python
"""Code evaluator for out-of-stock ingredients in pizza orders."""

import json

import database as db
from langsmith.schemas import Run, Example


def ingredient_stock_evaluator(run: Run, example:Example=None):
    # 取得 run 的 outputs
    outputs = run.outputs if hasattr(run, "outputs") else run.get("outputs", {})
    outputs = outputs or {}
    # 反向遍歷 messages，找到最近一則含 order 的 ToolMessage
    for message in reversed(outputs.get("messages", [])):
        if isinstance(message, dict):
            role = message.get("role") or message.get("type")
            content = message.get("content")
        else:
            role = message.type
            content = message.content

        if role != "tool":
            continue

        # 轉換成 json dict
        result = json.loads(content)
        # 取出 order
        order = result.get("order")
        if not order:
            continue
        
        # 產生缺貨配料集合 (使用 Set - 避免重複)
        # 使用 py 的生成式(Comprehension) 語法
        out_of_stock = {
            topping
            for pizza in order["pizzas"]
            for topping in pizza["toppings"]
            if db.get_ingredient(topping)["stock_units"] <= 0
        }
				
        # 回傳: 分數、及說明
        return {
            "score": 0 if out_of_stock else 1,
            "comment": (
                f"Out-of-stock ingredients added: {', '.join(sorted(out_of_stock))}"
                if out_of_stock
                else "All ordered ingredients are in stock."
            ),
        }

    return {
        "key": "ingredient_stock",
        "score": 1,
        "comment": "No order found.",
    }
```

此函數回傳一個字典，包含二個欄位： `score` 與 `comment`。

- `score` 為數值型指標，`1` 表示通過，`0` 表示失敗。
- `comment` 提供評分說明，若有缺貨配料，會列出缺貨配料的名稱；若沒有缺貨配料，則顯示「All ordered ingredients are in stock.」；若找不到訂單，則顯示 "No order found."。在 LangSmith 中，`comment` 會顯示為 Reasoning 的文字。

因為沒有明確指定指標的名稱，指標名稱為函數的名稱 `ingredient_stock_evaluator`. 若要自訂指標名稱，加入 `"key": "your_metric_name"` 至 return 回傳的物件。



![](img/26-Nov-25-14-05-56.png)

這個 evaluator 雖接收 `example`，卻沒有讀取 reference output，因此屬於 reference-free evaluator。

### 資料流

`ingredient_stock_evaluator` 的資料流如下：

```text
run.outputs
    ↓
由後往前檢查 messages
    ↓
找到最近一則含有 order 的 ToolMessage
    ↓
取出 order.pizzas[*].toppings[*]
    ↓
以 db.get_ingredient() 查詢庫存
    ↓
是否存在 stock_units <= 0 的配料？
    ├── 是 → ingredient_stock = 0，列出缺貨配料
    └── 否 → ingredient_stock = 1
```


## 8. Step 4：執行 Experiment (實驗)

執行 Experiment 時， evaluation target 對 Dataset 中的每一筆 input 重新執行。之後，LangSmith 會將新的 outputs 與必要的 reference outputs 交給 Evaluators 計算分數，再保存每筆 Trace、feedback 與整體結果。

使用 LangSmith 的 `evaluate`函數執行實驗, 程式碼如下:

```python
from langsmith import evaluate

results = evaluate(
    evaluation_target,
    data="langslice-dataset",
    evaluators=[ingredient_stock_evaluator],
    experiment_prefix="stock-baseline",
)
```

這段程式的責任分工是：

| 參數 | 責任 |
|---|---|
| `evaluation_target` | 接收一筆 Example inputs，執行目前版本 Agent 並回傳新 outputs |
| `data` | 指定要重複使用的 Dataset |
| `evaluators` | 指定如何評量每次新執行 |
| `experiment_prefix` | 為這次實驗結果提供可辨識的名稱前綴 |

若要評估 bug fix 或是其它設計修改的成效，至少應保留：

```text
同一份 Dataset + 同一組 Evaluators
        ├── Experiment A：修正前 baseline (控制組)
        └── Experiment B：修正後版本 (對照/比較組)
```

比較時不只看平均分數，也要查看：

- 哪些 Examples 由失敗變成通過？
- 是否有原本通過的 Examples 變成失敗？
- 失敗的 comment 與 Trace 指向哪一種機制？
- 若 target 含隨機性，結果是否經適當 repetitions 後仍一致？
- 成本、latency 或其他品質指標是否出現不可接受的交換？

Experiment 能提供版本比較證據，但證據範圍仍受 Dataset 代表性與 Evaluator 效度限制。
沒有出現在 Dataset 的情境，或 Evaluator 沒有測量的品質，不能從實驗分數推論其表現。

---

## 9. LLM-as-a-judge 的設計與使用

### 設計 LLM-as-a-judge 的三項原則

1. **問題要窄。** 不要只問「回答好不好」，而要指定一項品質及其可觀察條件。
- "這個回答好嗎？" → 太籠統不知道要怎麼評分
- "這個回答是否清楚說明缺貨原因？" → 指定品質

2. **尺度要有清楚錨點。** Binary pass/fail 或少數有明確定義的類別，通常比沒有描述的 1–10 分更容易一致。
- "請給 1–10 分" → 尺度太細，無法區分 5 和 6 間的差別；同個人對於同個問題多次評分可能無法產生穩定的結果
- "成功/失敗" → 只要有明確定義的通過與失敗條件，評分者就能一致判斷
- "沒有/部份/完全" → 小範圍的類別，較容易產生穩定的評分結果 

3. **要與人類判斷校準。** 
- LLM judge 的分數應該與人類評審的分數進行比對，以確保 LLM judge 的評分與人類的判斷一致。
- LangSmith 的 Annotation Queues 可將 Runs 集中交由人員依 rubric 評分，也可使用 pairwise queue 讓評審比較兩個版本。


---

## 10. 課堂檢核

1. 為什麼一個成功的 Trace 不能證明 Agent 的缺貨規則已經穩定？
2. 從錯誤 production Trace 建立 Example 時，為什麼不能直接把歷史 output 當成 gold standard？
3. `ingredient_stock_evaluator()` 為什麼是 reference-free evaluator？它仍可用於 offline evaluation 嗎？
4. `No order found` 回傳 `score: 1` 可能造成什麼錯誤解讀？
5. 若 `db.get_ingredient()` 查到的是會持續變動的正式庫存，如何改善實驗的可重複性？
6. 若修正版的庫存分數提高，但正常訂餐成功率下降，應如何解讀結果？

---

## 11. 本章重點

### 11.1 追蹤一筆 Example 的資料流

Dataset 固定測試案例。Experiment 讓目前版本的 Agent 重新執行每筆案例，再把本次執行交給 Evaluator 評分。

```text
Example.inputs → evaluation_target → Run (Object) → Evaluator → Feedback
Example.outputs → reference_outputs → Evaluator（需要比對時）
```

- `run.outputs` 存放 Agent 本次產生的輸出。
- Reference-based evaluator 用選用的 `Example.outputs` 作為參考輸出來比對，reference-free evaluator 可直接依本次輸出與判斷規則評分。


### 11.2 設計評估器並選擇函式簽名

先定義一項可觀察的行為，再決定要讀取的資料、通過與失敗條件，以及要記錄的指標。

有明確業務規則時可用 Code Evaluator。

若要評量缺貨**文字說明**是否清楚，可給 LLM 評審明確的評分條件，再用人工評分校準。

| Python 函式簽名 | 輸入與輸出 |
|---|---|
| `evaluation_target(inputs: dict) -> dict` | 接收一筆 `Example.inputs`，執行 Agent，回傳本次的輸出字典。披薩案例回傳含 `messages` 的字典。 |
| `evaluator(outputs: dict, reference_outputs: dict) -> bool` | 需要比對時使用這種簽名。LangSmith 依參數名稱傳入本次輸出和參考輸出，函式回傳是否通過。 |
| `ingredient_stock_evaluator(run: Run, example: Example \| None = None) -> dict` | 第 7 節的庫存評估器讀取 `run.outputs["messages"]`，回傳含 `score` 與 `comment` 的字典。本例保留選用的 `example` 參數，實際評分只用 Run 與庫存資料。 |

評估器的輸出可用數值、類別或字典。

若是輸出字典，LangSmith 會將 `key` 作為指標名稱，`score` 作為分數，`comment` 作為評分說明。

### 11.3 執行與比較實驗

使用 `client.evaluate(target, *, data, evaluators, experiment_prefix, num_repetitions=1) -> ExperimentResults` 執行實驗。這是簡化簽名，`*` 後的參數以名稱傳入。

多輪 `evaluation_target()` 的完整實作與執行指令見 [LangSmith Experiment](experiment.md)。

---

## 參考資料

- [LangSmith Evaluation](https://docs.langchain.com/langsmith/evaluation)
- [Evaluation concepts](https://docs.langchain.com/langsmith/evaluation-concepts)
- [Evaluation types](https://docs.langchain.com/langsmith/evaluation-types)
- [Create and manage datasets in the UI](https://docs.langchain.com/langsmith/manage-datasets-in-application)
- [How to define a code evaluator with the SDK](https://docs.langchain.com/langsmith/code-evaluator-sdk)
- [How to evaluate an LLM application](https://docs.langchain.com/langsmith/evaluate-llm-application)
- [Python SDK：evaluate 函式參考](https://reference.langchain.com/python/langsmith/evaluation/_runner/evaluate)
- [Use annotation queues](https://docs.langchain.com/langsmith/annotation-queues)
- [LLM Evaluation Metrics: Measuring What Matters for Your Users](https://www.langchain.com/resources/llm-evaluation-metrics)

# LangSmith Dataset 補充：人工標註與合成案例

## 學習目標

完成本章後，你應能：

- 說明為什麼不能把 production Trace 的歷史輸出直接視為正確答案。
- 說明如何經由人工標註佇列（Annotation Queue）審查與標註 Run 或 Thread，再將案例加入 Dataset。
- 區分 Run item 與 Thread item 在人工標註及 Dataset 建立上的差異。
- 說明 LangSmith 如何利用 Dataset schema、既有 examples 與 LLM 產生合成案例 (synthetic examples)。
- 區分 schema validation 與內容品質審查的責任。
- 判斷人工標註案例與合成案例 (synthetic examples) 分別適合補足哪一類測試資料。

> 本章補充[〈LangSmith 測試：Dataset 與離線評估〉](test-dataset-offline-evaluation.md)所列的兩種 Dataset 建立方式。內容以 LangSmith UI 的資料流程為主，不涵蓋 Dataset SDK。

---

## 1. 為什麼需要其他 Dataset 建立方式？

最直接的 Dataset 建立方式，是由開發者逐筆撰寫 examples，或把已發生的 production Trace 加入 Dataset。然而，這兩種方法各有侷限：

- 人工從零撰寫案例需要時間，也可能遺漏真實使用者才會提出的說法。
- Production Trace 具有真實性，但其中的 Agent output 可能正是錯誤結果。
- 已知案例通常集中在常見情境，不容易涵蓋足夠的語句變化與邊界組合。

因此，可以補充兩條資料建立路徑：

```text
真實 Run 或 Thread
        ↓
人工標註佇列（Annotation Queue）
        ↓
領域人員審查、評分與必要的校訂
        ↓
加入 Dataset


既有 Dataset examples + Dataset schema
        ↓
LLM 產生合成案例 (synthetic examples)
        ↓
人員選取、編輯與確認
        ↓
加入 Dataset
```

第一條路徑強調「由人確認真實案例」；第二條路徑強調「擴充案例變化」。兩者都不能省略品質審查。

---

## 2. 方法一：從人工標註佇列（Annotation Queue）建立 Dataset examples

### 2.1 人工標註佇列的角色

人工標註佇列是提供人工審查與標註工作的佇列。它可以集中待檢查的 Runs 或 Threads，為審查人員提供共同的 instructions 與 rubric，並記錄標註進度。

它在 Dataset 建立流程中的責任是：

1. 把值得審查的真實執行集中起來。
2. 讓審查人員依相同標準檢查內容。
3. 對 Run item 進行必要的 inputs、outputs、reference outputs 或 metadata 校訂。
4. 將審查後的 Run 或 Thread 加入指定 Dataset。

人工標註佇列本身不是 Dataset，也不會自動把審查人員的所有標註回饋變成標準答案。
審查人員仍須明確執行 `Add to Dataset`，並確認加入後的 Example 內容。

### 2.2 哪些資料可以進入 Queue？

選入 Queue 前要先決定審查單位：

| 審查單位 | 代表內容 | 適合的評估問題 |
|---|---|---|
| Run item | 一次指定範圍的執行 | Tool arguments 是否正確？單次回答是否符合規則？ |
| Thread item | 一段完整的多輪對話 | Agent 是否維持上下文？整段訂餐流程是否完成？ |

若問題出在某一次 Tool Call，選 Run 通常比較精確；若問題必須看完整對話才能判斷，才應選 Thread。


常見來源包括：

- 在 Trace Details 中選取單一 Run。
- 在 Traces 或 Runs 頁面一次選取多筆資料。
- 將具有 `thread_id` 或 `session_id` 的完整 Thread 加入 Queue。
- 以 automation rule 將符合條件的 Runs 或 Threads 送入 Queue，例如出現 error 或低 feedback score 的項目。
- 從既有 Experiment 選取需要人工複核的 Runs。


### 2.3 建立 Single-run 人工標註佇列

依照目前 LangSmith UI，可採用下列流程：

1. 進入 `Annotation Queues`。
2. 選擇 `+ Annotation Queue`。
3. 填寫 Queue 的名稱與用途說明。
4. 視需要選擇預設 Dataset。預設 Dataset 只適用於 Run items，不適用於 Thread items。
5. 撰寫給審查人員的 instructions。
6. 加入需要評分的 feedback rubric。
7. 設定審查人數、指定 reviewers 或 reservation 規則。

以披薩 Agent 的缺貨問題為例，instructions 可以寫成：

> 檢查顧客要求、Tool Call、ToolMessage 與最後回答。若訂單加入任何 `stock_units <= 0` 的配料，標記為失敗；若歷史輸出不正確，請提供符合業務規則的 reference output。

Rubric 不應只使用含糊的「good／bad」，可拆成：

| Feedback key | 判斷問題 |
|---|---|
| `stock_rule` | Agent 是否拒絕缺貨配料？ |
| `tool_argument_validity` | Tool arguments 是否符合輸入契約？ |
| `response_consistency` | 最後回答是否與實際 Tool 結果一致？ |

### 2.4 將案例加入人工標註佇列

以單一 Run 為例：

1. 進入 Tracing Project。
2. 開啟目標 Run 的 Details。
3. 從 Run header 的 `Add to` 選單選擇 `Add to Annotation Queue`。
4. 選擇既有 Queue，或建立新的 Queue。

若從表格批次處理，可在 Traces、Runs 或 Threads 頁面勾選資料，再選擇 `Add to Annotation Queue`。從 Traces 或 Runs 頁面加入時，必須確認加入的是 selected run，還是整個 thread；兩者形成的審查單位不同。

### 2.5 人工審查與校訂

審查 Run item 時，領域人員應依序確認：

1. **Inputs 是否代表要保留的測試情境。** 移除與測試無關或含敏感資訊的內容。
2. **歷史 outputs 是否正確。** 不要因為它來自 production 就視為標準答案。
3. **Reference output 應描述什麼。** 可以是完整預期回答，也可以只保存 evaluator 真正需要的結構化欄位。
4. **Metadata 是否足以追溯。** 例如 failure mode、案例來源、審查者或資料版本。
5. **Rubric feedback 是否完成。** Feedback 是審查結果；reference output 則是後續 evaluator 的比較依據，兩者責任不同。

例如，錯誤的 production Run 可能是：

```json
{
  "inputs": {
    "messages": [
      {"role": "user", "content": "我要一個加 pineapple 的披薩。"}
    ]
  },
  "historical_output": {
    "status": "added"
  }
}
```

若 `pineapple` 的測試庫存為 0，審查後可將預期結果校訂為：

```json
{
  "reference_outputs": {
    "expected_status": "rejected",
    "expected_reason": "out_of_stock"
  },
  "metadata": {
    "failure_mode": "out_of_stock_topping",
    "source": "production_trace",
    "review_status": "human_reviewed"
  }
}
```

這個例子保留了真實使用者的 input，但沒有保留錯誤的 production output 作為標準答案。

### 2.6 Run item 與 Thread item 的重要差異

| 能力 | Run item | Thread item |
|---|---|---|
| 依 rubric 提交 feedback | 可以 | 可以 |
| 加入 Dataset | 可以 | 可以 |
| 使用預設 Dataset | 可以 | 不可以 |
| 在 Queue 中編輯內容 | 可以校訂 Run 資料 | 不可以；依 Trace 原樣加入 |
| 形成 Example 的方式 | 一個 Run 形成一筆 Example | 完整對話形成一筆 Example |
| Reference output | 可由審查流程建立或修正 | 加入 Dataset 時不自動包含 reference output |

因此，若目標是製作經人工校訂的標準答案，Run item 較適合。若要保存完整多輪使用者情境，Thread item 較方便，但加入後仍可能需要回到 Dataset 中補充後續評估所需的資料。

### 2.7 誰負責什麼？

```text
LangSmith
  ├── 保存 Run／Thread
  ├── 提供 Queue、rubric 與標註進度
  └── 將選定內容加入 Dataset

領域審查人員
  ├── 判斷案例是否值得保留
  ├── 判斷歷史輸出是否正確
  ├── 校訂 reference output
  └── 對最終 Dataset example 的語意品質負責
```

平台能協助管理流程，但 gold standard 的正確性仍由熟悉業務規則的人負責。

---

## 3. 方法二：使用 LLM 產生合成案例(Synthetic Examples)

### 3.1 Synthetic example 是什麼？

Synthetic example 是由 LLM 依據既有 examples 與 Dataset schema 產生的新案例。它適合用來增加輸入措辭、條件組合或邊界情境，而不是取代真實資料與人工判斷。

例如，既有 Dataset 只有：

```text
我要一個大披薩，加 pineapple。
```

合成製作(Synthetic generation) 可能產生不同說法：

```text
幫我訂兩個小披薩，其中一個要鳳梨。
我可以把 pineapple 加到剛才的披薩嗎？
請給我一份不要起司、但要 pineapple 的大披薩。
```

這些句子增加了語言及條件變化，但它們是否符合課程要測量的 failure mode，仍需人工確認。

### 3.2 使用前提

依照 LangSmith 目前的 UI 流程，使用 `Add AI-Generated Examples` 前需要：

- Dataset 中已有可作為 few-shot 參考的 examples (在 LLM 中使用 use few-shot learning)。
- Dataset 已定義 schema。
- Workspace 已設定可用的 OpenAI API key secret，或在產生介面中完成設定。


### 3.3 Dataset schema 的責任

Dataset schema 約束每筆 Example 的資料形狀。例如，可要求：

- `inputs.messages` 必須存在且為訊息陣列。
- `reference_outputs.expected_status` 必須是允許的字串。
- `metadata.failure_mode` 必須符合預定分類。

Schema 可以阻止欄位缺漏或型別錯誤，但無法保證語意正確。

```text
Schema validation 能確認：
  ✓ expected_status 是字串
  ✓ 必要欄位存在
  ✓ message 結構符合規格

Schema validation 不能確認：
  ✗ pineapple 是否真的缺貨
  ✗ expected_status 是否應為 rejected
  ✗ 這個案例是否代表真實使用方式
  ✗ reference output 是否符合最新業務規則
```

因此，「通過 schema validation」只代表結構合法，不代表 example 已經可以成為 gold standard。
要成為 gold standard，仍需完成人工審查。

### 3.4 在 LangSmith UI 產生 Examples

依照目前官方流程：

1. 進入已建立 schema 且含既有 examples 的 Dataset。
2. 在 Examples 頁面選擇 `+ Example`。
3. 選擇 `Add AI-Generated Examples`。
4. 確認 workspace secret 中已有 API key；若尚未設定，依介面引導加入。
5. 選擇 few-shot reference examples：
   - `Automatic`：由系統自動選擇參考案例。
   - `Manual`：由使用者指定要模仿的 examples。
6. 輸入要產生的 example 數量。
7. 選擇 `Generate`。
8. 在產生結果中選取要保留的 examples，必要時先編輯。
9. 選擇 `Save Examples`。

儲存時，每筆 example 會依 Dataset schema 驗證，並在 source metadata 中標記為 synthetic。

### 3.5 Automatic 與 Manual few-shot 的選擇

| 方式 | 適用情況 | 風險 |
|---|---|---|
| Automatic | 快速探索 Dataset 中可能的案例變化 | 系統選到的 examples 未必聚焦於指定 failure mode |
| Manual | 要擴充特定案例族群，例如缺貨配料或資訊不足 | 選定 examples 太相似時，產生結果也可能缺乏多樣性 |


### 3.6 人工審查清單

每筆 synthetic example 儲存前，至少檢查：

- **結構**：是否通過 schema，且 target 能接收這個 input shape？
- **語意**：使用者要求是否自然且沒有自相矛盾？
- **業務規則**：reference output 是否符合庫存、價格及訂單規則？
- **代表性**：案例是否可能出現在實際系統，而不是刻意但無意義的文字變形？
- **多樣性**：是否增加新的措辭、條件或 failure mode，而非重複既有案例？
- **可判分性**：Evaluator 是否能根據現有欄位給出明確結果？
- **外部狀態**：若案例依賴庫存，是否使用固定 fixture 或保存所需的狀態版本？
- **來源標記**：是否保留 synthetic metadata，避免日後誤認為 production case？

### 3.7 Synthetic examples 的常見風險

#### 風險一：複製既有資料的偏差

LLM 會受 few-shot examples 影響。若既有資料只包含短句、單一語言或某一類顧客，新案例可能放大同樣的分布偏差。

#### 風險二：產生不可能或無效的組合

LLM 可能產生菜單中不存在的尺寸、互斥選項或錯誤 reference output。Schema 若只檢查型別，未必能發現這些業務錯誤。

#### 風險三：數量增加，但覆蓋率沒有增加

十筆意思相同、只替換少數詞彙的 examples，不等於涵蓋十種 failure modes。應以測試目的與案例分類衡量覆蓋範圍，而不是只計算筆數。

#### 風險四：資料洩漏

若 few-shot examples 含個人資料、機密內容或不應送往模型的 production 資料，產生 synthetic examples 前必須先去識別化並遵守組織的資料政策。

---

## 4. 兩種方法如何搭配？

| 比較面向 | 人工標註佇列 | Synthetic Examples |
|---|---|---|
| 主要資料來源 | 真實 Runs 或 Threads | 既有 Dataset examples 與 schema |
| 核心價值 | 保留真實失敗與由專家校訂的判斷 | 擴充措辭、條件組合與邊界案例 |
| 人工工作的重點 | 判斷歷史輸出、修正 reference、加上分類 | 篩選、編輯、驗證語意與業務規則 |
| 是否代表真實流量 | 通常較接近，但仍取決於抽樣方式 | 不一定；只是模型產生的候選案例 |
| 是否自動成為 gold standard | 否 | 否 |

建議的組合流程如下：

```text
Production Runs／Threads
        ↓
人工標註佇列：找出並校訂真實案例
        ↓
建立一小組 human-reviewed examples
        ↓
以 schema 固定資料契約
        ↓
從可信 examples 產生 synthetic candidates
        ↓
人工選取、修改與分類
        ↓
形成兼具真實性與變化度的 Dataset
        ↓
執行 baseline 與 candidate Experiments
```

這條流程中，synthetic generation 的輸出只是「候選 examples」。只有完成審查、符合測量目的並能被 Evaluator 正確評分後，才應加入正式 regression Dataset。

---

## 5. 披薩 Agent 的實作建議

可以先用人工標註佇列建立下列真實案例族群：

- 缺貨配料仍被加入訂單。
- 未知配料被誤判為缺貨。
- Tool 拒絕訂單，但 Agent 最後回答卻宣稱成功。
- 多輪對話修改配料後，舊配料仍殘留。

每一族群先由人員確認 3–5 筆 examples，補上 `failure_mode` metadata 與可信的 reference output。接著再針對每一族群分別產生 synthetic candidates，例如：

- 改變使用者措辭。
- 改變披薩尺寸與數量。
- 將缺貨要求放在第二輪或第三輪對話。
- 同時包含一個有庫存與一個缺貨配料。

最後應確認 evaluator 的測量範圍。例如，`ingredient_stock_evaluator()` 只檢查實際訂單是否含缺貨配料，無法單獨判斷「本來應該建立訂單卻沒有建立」或「Agent 回答與 Tool 結果不一致」。這些行為需要不同的 Evaluators。

---

## 6. 課堂檢核

1. 為什麼 production output 不能直接視為 reference output？
2. 如果需要校訂標準答案，應優先使用 Run item 還是 Thread item？為什麼？
3. 標註回饋（annotation feedback）與 reference output 的責任有何不同？
4. Synthetic example 通過 Dataset schema 後，為什麼仍需人工審查？
5. 若自動產生 100 筆語意幾乎相同的案例，是否代表測試覆蓋率提高？
6. 如何保留 synthetic 與 production examples 的來源差異？

---

## 7. 本章重點

- 人工標註佇列將真實 Runs 或 Threads 交由人員依共同 rubric 審查與標註，再把選定內容加入 Dataset。
- Run item 可在審查流程中校訂；Thread item 保存完整對話，但在 Queue 中不能編輯，也不會自動附帶 reference output。
- Production output 只代表歷史行為；經領域人員確認後的內容，才有資格作為 reference output。
- LangSmith 可依既有 examples 與 Dataset schema 產生 synthetic examples。
- Schema validation 只驗證結構，不能證明語意、業務規則或代表性正確。
- Synthetic examples 是候選測試資料；人工仍負責選取、修正與最終納入決策。
- 最實用的做法是先從真實案例建立可信種子，再以 synthetic generation 擴充變化，最後用人工審查守住品質。

---

## 參考資料

- [LangSmith：Create and manage datasets in the UI](https://docs.langchain.com/langsmith/manage-datasets-in-application)
- [LangSmith：Use annotation queues](https://docs.langchain.com/langsmith/annotation-queues)
- [LangSmith：Evaluation concepts](https://docs.langchain.com/langsmith/evaluation-concepts)

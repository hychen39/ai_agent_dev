# Guided Lab：匯入 Trace 並建立 Dataset Examples

本練習接續[講義第 4.3 節「從 Trace 建立 Dataset Example」](test-dataset-offline-evaluation.md#43-從-trace-建立-dataset-example)。你將匯入 LangSlice 披薩 Agent 的歷史執行紀錄，挑選兩個案例，整理成可供後續測試使用的 Dataset Examples。

## 1. 學習目標與準備

完成後，你能：

- 使用 `upload_traces.py` 將指定 JSON 檔案匯入 LangSmith project，並確認上傳結果。
- 使用 `in any run` 找出曾呼叫 `add_pizza_to_order` 的 Trace。
- 將兩筆 Trace 的 root run 加入 Dataset，核對 Example 的輸入、輸出與資料來源。

活動預估 **20 分鐘**：匯入 4 分鐘、篩選與挑選案例 4 分鐘、建立 Examples 5 分鐘、核對資料 3 分鐘、操作後回顧 4 分鐘。請先依步驟完成操作，再回答文末的回顧問題。

課前請備妥：

- `uv`、Python 3.11 以上版本，以及可存取課堂 workspace 的 LangSmith API key。
- [lca-langsmith-essentials](https://github.com/langchain-ai/lca-langsmith-essentials) 專案；確認 `langgraph-agent/traces/` 內有 `upload_traces.py`、`traces-1.json` 及 `pyproject.toml`。
- 已登入 [LangSmith](https://smith.langchain.com/)，可建立 tracing project 與 dataset。

本次使用現成的歷史紀錄，上傳不會重新執行 Agent，也不需要模型供應商的 API key 或啟動 Agent Server。環境安裝與登入請在課前完成。

### 本次資料如何移動？

**Run** 是一個執行步驟，例如工具呼叫。**Trace** 是一輪互動的完整執行樹，最上層的 **root run** 代表 Agent 本輪執行；其他步驟是它的子 run。**Thread** 則將同一段對話的多輪 Trace 分組。

**Dataset** 保存測試案例，每筆案例稱為 **Example**。Example 的 `inputs` 是未來測試的輸入；`outputs` 可保存參考輸出（reference output），供後續評估比較。

```text
traces-1.json：既有的執行紀錄
    ↓ upload_traces.py 匯入
Tracing Project：保存 Trace 與各層 Run
    ↓ 學生篩選、檢視並選取 root run
Add to Dataset
    ↓
Dataset：保存選定案例的 inputs、outputs
```

## 2. 匯入 traces-1.json

本步驟以 `traces-1.json` 為輸入，將歷史執行紀錄寫入你的練習 project。詳細說明可參考[匯入指南](upload_traces_1_guide.md)。

### 步驟 1：設定練習 project

從你存放專案的工作目錄進入 `traces` 資料夾：

```bash
cd lca-langsmith-essentials/langgraph-agent/traces
uv sync --upgrade
```

在此資料夾建立或編輯 `.env`，填入可用的 key，並將 `s1234567` 換成自己的學號：

```dotenv
LANGSMITH_API_KEY=填入你的_LangSmith_API_key
LANGSMITH_PROJECT=langslice-traces-1-s1234567
```

本練習明確使用 `traces/.env`。程式的 `load_dotenv(override=True)` 會載入其中設定，覆蓋 shell 中的同名環境變數。請勿將 API key 放入作答紀錄或截圖。

### 步驟 2：指定檔案並上傳

在相同資料夾執行下列指令，將 `s1234567` 換成自己的學號：

```bash
uv run python upload_traces.py --input traces-1.json --project langslice-traces-1-s1234567
```

`--input` 的程式預設值是 `traces.json`，本次需自行指定檔名。`--project` 優先於 `.env` 的 `LANGSMITH_PROJECT`。

### 步驟 3：確認上傳結果

本份資料包含 **215 個 Run、13 個 Trace、10 個 Thread**。終端機成功完成時，預期可看到以下訊息；最後一行應顯示你自己的 project 名稱：

```text
Loaded 215 runs from traces-1.json
...
Verified 215/215 runs landed.
Done! Uploaded 13 traces across 10 threads to 'langslice-traces-1-s1234567'.
```

開啟 LangSmith，切換到 API key 對應的 workspace，再進入你的 tracing project。時間篩選選擇最近兩天，確認可看到 Trace。

程式會將資料時間移到最近約一天內，並重新產生識別 ID。**同一份資料重複上傳會新增一批紀錄**；若終端機已確認上傳完成、網頁卻沒有資料，先核對 workspace、project、時間篩選並重新整理。

## 3. 找出曾執行加入披薩工具的 Trace

`add_pizza_to_order` 是將披薩加入訂單的工具。本步驟要找出「執行樹中曾呼叫這個工具」的 Agent Trace。

### 步驟 4：搜尋含指定工具的 Trace

1. 在 tracing project 切換到 **Thread** 檢視。
2. 將搜尋列左側的比對範圍設為 **`in any run`**。
3. 在搜尋列輸入：

   ```text
   name:add_pizza_to_order AND run_type:tool
   ```

4. 確認表格顯示符合條件的 Agent Trace。

![第 4.3 節搜尋示意：使用 in any run 比對工具名稱與 run_type。](img/26-Oct-28-09-58-02.png)

`in any run` 會比對 root 與各層子 run。符合條件的工具位於子 run 時，Traces 表格仍顯示包含它的整筆 Trace。圖片中的 project 名稱是講義示意，操作時使用自己的 project。

若畫面使用 **Add filter**，請依[官方篩選說明](https://docs.langchain.com/langsmith/filter-traces-in-application)設定「執行樹包含 name 為 `add_pizza_to_order`、run_type 為 `tool` 的 run」，再回到 Traces 檢視挑選案例。

### 步驟 5：檢視並挑選兩個案例

打開搜尋結果，展開執行樹，選出下列兩種情境各一筆：

| 案例 | 挑選方式 | 查看內容 |
|---|---|---|
| A：加入披薩 | 工具回傳內容的 `status` 為 `added` | 工具輸入中的尺寸、配料，以及回傳的 `status` |
| B：不支援的配料 | 工具輸入含 `marshmallows` | 工具回傳的 `status`、`reason`，以及 Agent 最後如何回應 |

工具回傳若以訊息呈現，請展開其 `content` 閱讀 JSON 內容。接著回到 root run，查看 Agent 最後的回覆。案例 B 可從使用者訊息 `great, and one more large thin crust with marshmallows and mushrooms` 定位。

看完後回到 Traces 列表，保留這兩筆 Trace，供下一步加入 Dataset。

## 4. 將兩筆 Trace 加入 Dataset

### 步驟 6：建立空的練習 Dataset

到 **Datasets & Experiments**，選擇 **+ New Dataset → Create from scratch**，名稱填入 `langslice-trace-examples-s1234567`，將學號換成自己的。建立空 Dataset，本次保留原始 inputs、outputs，不設定額外的資料轉換。

### 步驟 7：加入選定的 root run

1. 回到原 tracing project 的 **Traces** 檢視，保留 `in any run` 的搜尋條件。
2. 勾選案例 A、B 的 Trace 列。確認所選的是 **`langslice_pizza_agent` 的 root run**。
3. 點選下方 **Add to Dataset**，選擇剛才建立的 Dataset，確認加入。

![第 4.3 節操作示意：勾選 Agent Trace 後，使用下方 Add to Dataset。](img/26-Oct-28-10-00-13.png)

圖片示範選取一筆；本次請加入兩筆。也可在 root run 詳細頁使用 **Add to → Dataset** 逐筆加入。操作入口可參考[官方 Dataset 文件](https://docs.langchain.com/langsmith/manage-datasets-in-application)。

### 步驟 8：核對 Example 的資料來源

開啟 Dataset 的 **Examples**，確認共有 **2 筆**，逐筆開啟內容並核對：

1. 開啟 Example 的 inputs，與來源 root run 的 inputs 比對，確認 `messages` 內容對應。
2. 展開 inputs 的 `messages`，查看本輪使用者輸入與先前對話。案例 B 可看到前面點餐的訊息。
3. 開啟 Example 的 outputs，與來源 root run 的 outputs 比對。
4. 展開 outputs 的 `messages`，找到最後一則 Agent 回覆，確認它對應剛才查看的案例。

這份資料的 root run inputs、outputs 都使用 `messages` 欄位。工具子 run 的 inputs 則是尺寸、配料等參數。**加入哪個 run，會決定 Example 保存哪一層的輸入與輸出。**

從 Trace 複製的 outputs 是當時的歷史結果，需經審查後才能當成可信的參考輸出。本次先保留原始內容，供後續整理與測試使用。

## 5. 操作完成後的回顧問題

完成兩筆 Examples 後，先不看操作步驟，用自己的話回答以下問題。回答後再回到指令或畫面核對，每題以 1–2 句為原則。

1. 回想本次操作，`traces-1.json` 的資料先進入 LangSmith 的哪個地方？你接著透過哪個操作，將選定資料變成 Dataset Examples？
2. 執行上傳指令時，Agent 是否重新執行並呼叫 LLM？請說明這次上傳的資料來源。
3. 搜尋 `add_pizza_to_order` 時，為什麼要選 `in any run`？這個工具在 Agent 執行樹中的哪個位置？
4. 本次加入 Dataset 時選取的是 root run。如果改選 `add_pizza_to_order` 工具子 run，Example inputs 會有什麼差異？請各舉一個欄位說明。
5. 回想案例 A、B，哪一個工具回傳欄位能幫助你分辨「已加入」與「被拒絕」？案例 B 被拒絕的原因是什麼？
6. 從 Trace 複製到 Example 的 outputs，是否可以直接當成正確答案？在後續作為參考輸出前，你需要確認什麼？

## 6. 繳交內容

請繳交：

1. 終端機上傳完成訊息截圖，須包含 `Verified` 與目標 project 名稱。
2. Dataset 連結及 Examples 列表截圖，須能辨識兩筆案例。
3. 第 5 節六題回顧問題的簡答。

### 操作卡住時

| 現象 | 先檢查 |
|---|---|
| 找不到 `traces-1.json` | 終端機是否位於 `langgraph-agent/traces/`，`--input` 是否正確 |
| 上傳認證失敗 | `traces/.env` 的 key 是否可用，且能存取目標 workspace |
| 有 Trace，但搜尋不到 | 是否使用 Traces、`in any run`，以及正確的名稱和 `run_type` |
| Example inputs 只有尺寸與配料 | 是否選到了工具子 run；回到來源 Trace 選取 root run |

## 參考資料

- [原講義第 4.3 節](test-dataset-offline-evaluation.md#43-從-trace-建立-dataset-example)
- [將 traces-1.json 上傳至 LangSmith](upload_traces_1_guide.md)
- [LangChain Academy：lca-langsmith-essentials](https://github.com/langchain-ai/lca-langsmith-essentials)
- [Filter traces](https://docs.langchain.com/langsmith/filter-traces)
- [Create and manage datasets in the UI](https://docs.langchain.com/langsmith/manage-datasets-in-application)
- [Example data format](https://docs.langchain.com/langsmith/example-data-format)

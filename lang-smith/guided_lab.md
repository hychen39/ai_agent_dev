
# Guided Lab: 執行 LangSlice Agent 並使用 LangSmith Studio 觀察

## 目標

- 設定專案，使能執行 LangSlice Agent 及在 LangSmith Studio 觀察 Agent 的執行流程。


## 前置作業

已取得:

- OpenAI API Key
- LangSmith API Key

## 操作步驟

### Clone Respository

至 [GitHub - langchain-ai/lca-langsmith-essentials: LangChain Academy Course on LangSmith Essentials](https://github.com/langchain-ai/lca-langsmith-essentials) 去 clone 專案。

開啟 terminal, 切換到你的工作目錄，執行以下指令:

```bash
git clone https://github.com/langchain-ai/lca-langsmith-essentials.git
```

Repo 會被 clone 到 `lca-langsmith-essentials` 目錄。

Repo 的結構如下：

```text
lca-langsmith-essentials/
├── .env.example                # env template: copy to .env and add your keys
├── env_utils.py                # setup checker, invoked by each project's check_setup.py
├── BUGS.md                     # what the two bugs are (spoilers)
├── langgraph-agent/            # the main agent, the one the lessons follow
│   ├── agent.py                # system prompt, the nine tools, the create_agent call
│   ├── database.py             # knowledge base, ingredient catalog, menu, live orders
│   ├── langgraph.json          # points Studio at the agent and serves the chat UI
│   ├── run_agent.py            # terminal chat
│   ├── eval.py                 # runs the agent over a dataset (Module 2)
│   ├── stock_evaluator.py      # the Module 2 evaluator
│   ├── check_setup.py          # runs the root setup checker against this project
│   ├── ui/                     # customer chat UI, served on port 2024
│   └── traces/                 # recorded conversations, plus upload and download scripts
└── claude-sdk-agent/           # the same pizzeria on the Claude Agent SDK, same filenames
```

### 設定環境變數

切換到 `lca-langsmith-essentials` 目錄
執行以下指令，將 `.env.example` 複製為 `.env`

```bash
cd lca-langsmith-essentials
cp .env.example .env
```

用 VSCode 開啟 `.env`，設定以下環境變數:

```
# LangSmith: tracing and observability
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=<your LangSmith API Key>
LANGSMITH_PROJECT=langslice-pizza-agent

OPENAI_API_KEY=<your OpenAI API Key>

# App-level config: default dataset for the Module 2 evaluations
DATASET_NAME=langslice-dataset

# langgraph-agent (視你的需求而定，選擇要使用的模型與推理努力程度)
# PIZZA_AGENT_MODEL=openai:gpt-5-nano
# PIZZA_AGENT_REASONING_EFFORT=low
```

### Sync langgraph-agent 的 uv project

切換到 `langgraph-agent` 目錄，執行以下指令，安裝並升級專案所需套件:

```bash
cd langgraph-agent
uv sync --upgrade
```

### 啟動 Agent Server

在相同工作目錄下，輸入指令。

Windows OS Only
> 若是 Windows OS, 先強制 Windows 系統上的 Python 使用 UTF-8 編碼來處理輸入與輸出. 
>(在 Windows 系統上，Python 預設使用作業系統的區域語系編碼（例如台灣繁體中文 Windows 預設是 CP950 / Big5）)
>
>執行:
>```cmd
>set PYTHONUTF8=1
>```

啟動 Agent Server:

```bash
uv run langgraph dev
```

### 連至 LangSmith Studio

開啟 [Agent Chat UI](https://agentchat.vercel.app/)

輸入:
- Deployment URL: http://localhost:2024
- Graph ID: pizza_agent

### 訂購有缺貨配料的披薩

輸入以下的查詢訊息，測試缺貨配料的處理:

> 我想要一個大份手拍披薩，加 pepperoni 和 pineapple，再加一份 garlic knots，取餐人是 Amy，外帶，請直接確認訂單。

### 至 LangSmith Studio 觀察 Agent 的執行流程

開啟 [LangSmith Studio](https://studio.langsmith.com/)

路徑: Tracing > [你的專案名稱(langslice-pizza-agent)] 開啟專案

![](img/26-Nov-01-13-41-27.png)

找到方才對話(第一輸)產生的 Trace, 查看 `add_pizza_to_order`:

![](img/26-Nov-01-13-44-51.png)

### 開另一個對話緒 (Thread)

點選右上的 `New Thread`，開啟另一個對話緒。

![](img/26-Nov-01-13-46-52.png)

### 訂購披薩，選用菜單上沒有的配料

輸入以下的查詢訊息，測試不存在配料的處理:

> 我想要一個大份手拍披薩，加 marshmallows, 取餐人是 Amy，外帶，請直接確認訂單


### 至 LangSmith Studio 觀察第二個對話緒的 Agent 執行流程


![](img/26-Nov-01-13-51-52.png)

## 回答問題

1. 閱讀工具呼叫流程
在第一個案例中，找出 `add_pizza_to_order` 下的 `get_ingredient`。它的輸入與輸出分別是什麼？哪個欄位顯示 pineapple 已缺貨？

2. 追蹤缺貨後的處理
得知 pineapple 缺貨後，Agent 後續呼叫了哪些工具？請查看工具輸出與最終回覆，判斷訂單是否仍包含 pineapple，並列出證據。

3. 比較兩種配料問題
第二個案例中，`add_pizza_to_order` 回傳的 `status` 與 `reason` 是什麼？「菜單上沒有 marshmallows」與「pineapple 庫存為 0」有什麼不同？Agent 分別如何回應？
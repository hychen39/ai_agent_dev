# 為什麼需要 LangGraph？從固定流程到 Agent 的控制流程

## 學習目標

完成本章後，你應能：

- 說明單次 LLM 呼叫與多步驟應用程式的差異。
- 比較 Chain、Router 與自主 Agent 的控制流程。
- 說明開發者如何保留必要規則，同時讓 LLM 選擇下一步。
- 辨識 LangGraph 中 State、Node 與 Edge 的角色。

Note：
> 本章依據 [LangChain Academy 的 **Graph Motivation** 投影片](https://files.cdn.thinkific.com/file_uploads/967498/attachments/ecd/3cc/6d3/LangChain_Academy_-_Introduction_to_LangGraph_-_Motivation.pdf)整理，聚焦於 LangGraph 的設計動機。
> 文中的圖片皆擷取自原始 PDF，圖說標示原始頁碼。

## 1 前言

本單元從單次 LLM 呼叫的限制開始，說明為何開發者需要安排多步驟的工作流程, 洐生出 Chain、Router 與自主 Agent 的控制流程。
接著談到自主 Agent 引起的應用程式可靠性問題，帶出 LangGraph 的設計動機: 在提升自主性的同時，維持應用程式的可靠性。


## 2 單次 LLM 呼叫的限制

大型語言模型（Large Language Model，LLM）接收輸入內容，產生文字或其他結構化輸出。在最簡單的應用中，使用者提出問題，系統呼叫模型，接著回傳回答。

最簡單的模式: `Start → LLM → End`。這條路徑只有一次模型處理，沒有另外安排資料查詢或工具執行步驟。

![](img/26-Sep-08-16-14-41.png)

但此模式下，Agent 的知識和 LLM 學習的相同。

若使用者提出的問題超出模型的訓練資料或需要更多的推理，Agent 就可能無法回答。因為，Agent 沒有:
- 工具(Tools): 與外部程式或資料庫互動的能力。
- 外部資訊(External context): 取得 LLM 訓練資料以外的新資訊。
- 多步驟工作流程(Multi-step workflows): 安排多個步驟共同完成任務的能力

例如，使用者問：「我的訂單出貨了嗎？」模型需要取得這筆訂單的最新狀態。若輸入中沒有訂單資料，Agent 應用程式就必須安排查詢，才能讓模型根據實際資料回答。

過程中可能會使用到:

| 需求 | 作用 | 電商客服例子 |
|---|---|---|
| 工具（Tools） | 透過程式執行特定操作 | 呼叫訂單查詢工具 |
| 外部資訊（External context） | 提供模型回答所需的資料 | 傳入訂單狀態與配送規則 |
| 多步驟工作流程（Multi-step workflows） | 安排多個處理步驟共同完成任務 | 確認訂單編號、查詢資料、產生回答 |

因為很多複雜任務需要多步驟處理，無法只靠單次 LLM 呼叫完成，
開發者會擴展單一節點至多個節點，安排各步驟的執行順序，變成一個串鏈(Chain)

## 3 用固定控制流程組成 Chain

### 多個步驟的串鏈 Chain

為了完成前一節的多步驟任務，開發者需要安排各步驟的執行順序。
- 開發者依其領域知識，拆解任務，成一連串的步驟。

這個固定的串鏈稱為 **Chain**，每次呼叫都沿著相同的步驟執行。

![](img/26-Sep-08-14-00-02.png)


以訂單查詢為例，可以設計以下固定路徑：

> 接收有效訂單編號 → 查詢訂單(Tool) → 將結果交給 LLM 撰寫回答(LLM) → 回傳回答

這個設計中，開發者已決定何時查詢資料、何時呼叫模型。模型主要負責根據查詢結果組織回答內容。

### Chain 的限制

Chain 的執行步驟是固定的。
每次執行時，都執行相同的步驟過程，無法依問題的不同而改變執行的步驟。


## 4 LLM 控制流程：Agent

### 用 LLM 當大腦做決策

固定 Chain 適合步驟明確的任務。當同一個入口需要處理多種需求時，系統也可能需要根據使用者的意思選擇不同路徑。

例如，客服收到的問題可能是「訂單到哪裡了？」或「這項商品還有庫存嗎？」兩個問題需要不同查詢工具。

此時可以讓 LLM 判斷需求，再由程式將流程導向對應工具。

所以，當我們在應用程式中，**讓 LLM 參與決策，選擇下一步要執行的動作**，就形成了 Agent 的特徵:

`Agent ≈ control flow defined by an LLM`

![](img/26-Sep-08-14-12-51.png)




### Chain 與 Agent 的比較


| 比較項目 | 圖中的固定 Chain | LLM 參與控制流程的 Agent |
|---|---|---|
| 步驟順序 | 開發者預先安排 | 部分步驟由 LLM 的決策影響 |
| LLM 的作用 | 在既定步驟中產生內容 | 產生內容，也參與選擇下一步 |
| 執行路徑 | 沿著既定順序前進 | 可能依需求分支或重複執行 |
| 客服例子 | 每次查詢訂單後產生回答 | 先判斷需要查訂單或查庫存 |

![](img/26-Sep-08-16-12-58.png)

提醒:
- 決策的分支不一定全部由 LLM 負責
- 程式仍然可以用一般(程式)條件判斷建立分支。
  - 例如，依數值是否超過門檻選擇路徑
- LLM 的決策通常是依據文字或結構化資料，做質性判斷，選擇下一步要執行的動作。

### 不同自主性程度的 Agent: 從 Router 到 Fully Autonomous Agent

LLM 參與決策的程度不同，會影響 Agent 的自主性。

Router 與 Fully Autonomous Agent 是兩個極端的例子。

Router：
- LLM 只參與一次路徑選擇，之後的步驟由程式固定執行。
- LLM 控制程度最低
- 例如，判斷問題屬於訂單查詢後，就交給訂單處理流程。

全自主 Agent：
- 自己可**產生執行步驟或計畫**，決定要如何完成任務
- LLM 控制程度最高
- 例如, 顧客詢問「我的訂單出貨了嗎？」後，Agent 擬定計畫，先查訂單，再查配送進度，最後決定資訊是否足夠回答

![](img/26-Sep-08-14-46-21.png)


## 5 應用程式的自主性增加時面臨的挑戰

當應用程式的自主性增加時，彈性(Agency/Flexibility)提高了，但可靠性(Reliability)也變得更具挑戰。

在單純的 Code, 應用程式的行為是可預測的，因為:
- 相同的輸入會產生相同的輸出
- 低彈性、低自主性，但可靠性高。

但當應用程式逐漸往 單次LLM Call、Chain、Router 前進時，LLM 參與決策的程度增加:
- 相同的輸入不保證會產生相同的輸出
  - 應用程式不具確定性
- 高彈性、高自主性，但可靠性降低。 

![](img/26-Sep-08-14-55-05.png)


以客服為例，全自主的 Agent 可能會自擬計畫，去回答顧客的「訂單出貨了嗎？」問題。
- 每次產生的計畫內容可能都不相同

如何在提升自主性的同時，維持應用程式的可靠性，是開發者面臨的挑戰。

## 6 LangGraph 的動機：結合固定步驟與模型決策

LangGraph 的目的，就是在提升自主性的同時，維持應用程式的可靠性。

![](img/26-Sep-08-15-12-27.png)

作法:
- 開發者規劃必要的固定步驟，確保流程中重要的規則不被破壞。
- 在需要判斷的地方，讓 LLM 參與決策，選擇下一步要執行的動作。
- 在**有限度的循環與分支**，讓應用程式可以依需求調整執行步驟，增加彈性，但仍維持某種程度的可靠性。

應用程式的執行流程可以用圖(Graph)表示，節點(Node)代表執行工作，邊(Edge)代表節點間的連線或路由。

![](img/26-Sep-08-15-23-40.png)

為何會是 Graph 來表示流程？

### 固定的處理程序

在應用程式的流程中，開發者會發現有一些固定的步驟，必須由程式保證執行。

例如，先檢查查詢資格，再進行訂單查詢；完成查詢後，才產生使用者可見的回答。

![](img/26-Sep-08-15-28-11.png)

### 在需要判斷的位置加入 LLM

但是，在某些步驟中，需要由應用程式判斷下一步要執行的動作。

如果沒有明確的規則，就需要讓 LLM 參與決策，讓它變成一個「大腦」，決定下一步要執行的節點。

![](img/26-Sep-08-15-30-51.png)

在 Step 1 後，LLM 會根據目前的資訊判斷下一步要前往 Step 2 還是返回 Step 1。

### 使用 Graph 描述分支與循環

LangGraph 使用 Graph 描述應用程式有限的分支與循環
- 因為「有限」，所以可維持應用程式的可靠性

在 Graph 中
- 狀態(State)是節點間共用的資料，就是應用程式的 Memory
- 節點(Node)是執行工作的單位。讀取目前狀態，執行工作，回傳新的資訊，以更新狀態
- 邊(Edge)決定節點間如何移轉。
  - Normal Edge: 固定連接，節點執行完就前往下一個節點
  - Conditional Edge: 根據條件選擇下一個節點

![](img/langgraph-simple-graph.png)

LLM 參與決策的部分:
- Conditional Edge 可以依據程式判斷或 LLM 決策，選擇下一個節點。
- Node 內可以是:
  - Tool: 執行程式或查詢資料
  - LLM Call: 單次的 LLM 呼叫
  - Chain: 執行多步驟的固定流程
  - Agent: 另一個自主 Agent
  - RAG pipeline: 查詢外部資料，並將結果傳給 LLM 產生回答
  - Sub-graph: 另一個 Graph，作為子流程

## 7 Graph 的三個核心概念

LangGraph 中的三個核心概念：

| 概念 | 角色 | 例子 |
|---|---|---|
| State（狀態） | 流程目前共用的資料 | 庫存數量、訂單交期 |
| Node（節點） | 執行工作的單位，讀取狀態，執行工作後，更新 Graph 狀態 | 執行工具，取得最新庫存，更新回狀態 |
| Edge（邊） | 決定節點間如何移轉 | 取得最新庫存後，進入另個節點，回應使用者 |

LangGraph 做的事:工作流程編排（Workflow orchestration）


來源: [LangGraph Graph API 官方文件](https://docs.langchain.com/oss/python/langgraph/graph-api)。



## 參考資料

1. [LangChain Academy，*Introduction to LangGraph: Graph Motivation*。](/Users/hychen39/0work2/LangChain_Academy/intro_to_langgraph/materials/lca-lg-Graph_Motivation.pdf)。
2. LangChain， [Graph API overview](https://docs.langchain.com/oss/python/langgraph/graph-api)。查閱日期：2026-09-08。
3. LangChain， [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)。查閱日期：2026-09-08。
3. [LangGraph](https://www.langchain.com/blog/langgraph)
# Long-Term Memory Overview：讓 Agent 跨對話使用記憶


## 學習目標

完成本章後，你應能：

1. 說明 Short-Term Memory 與 Long-Term Memory 的存取範圍。
2. 區分 Semantic、Episodic 與 Procedural Memory。
3. 比較 Profile 與 Collection 的資料組織方式。
4. 說明 Hot Path 與 Background 更新的取捨。


## 一、為什麼 Agent 需要長期記憶？

記憶讓 Agent 能保存過去互動中的資訊，並在之後取回使用。例如，使用者 Alice 在第一次對話中告訴 Agent：

> 我偏好英文，也對科技與科學主題有興趣。

當 Alice 開啟另一段對話，要求 Agent 解釋一個新概念時，Agent 若能取回這些偏好，就能選擇合適的語言與例子。Alice 不需要每次重新介紹自己。

這個過程包含三個動作：

- **儲存（Store）**：從互動中找出值得後續使用的資訊，保存為記憶。
- **取回（Retrieve）**：根據目前的使用者與任務，找出相關記憶。
- **使用（Use）**：把記憶放入模型本次能讀到的上下文，協助產生回答。

將資訊存入儲存空間，只完成了第一步。
應用程式還需要安排取回與使用的流程。

### 1.1 同一段對話與跨對話

**Thread** 是一段可持續進行的對話，包含使用者與 Agent 的多次互動。LangGraph 使用 `thread_id` 識別不同的 thread。

**Short-Term Memory（短期記憶）** 保存同一個 thread 的上下文。例如，Alice 說「請把剛才的解釋改成三個重點」，Agent 需要讀取這段對話前面的內容，才能知道「剛才的解釋」指什麼。

**Long-Term Memory（長期記憶）** 保存可跨 thread 使用的資訊。例如，Alice 開啟新對話後，Agent 仍能取回她偏好的回答語言。

| 比較項目 | Short-Term Memory | Long-Term Memory |
|---|---|---|
| 存取範圍 | 同一個 thread | 跨不同 thread |
| 典型內容 | 對話歷史、目前任務狀態 | 使用者事實、過去經驗、可重用指令 |
| 主要用途 | 接續目前的對話或工作 | 在未來的對話重用資訊 |
| LangGraph 元件 | Checkpointer | Store |

**Checkpointer** 保存與恢復 thread 的狀態快照。**Store** 保存由應用程式組織、可跨 thread 取用的資料。兩者可以一起使用。

![](img/26-Sep-16-16-19-12.png)

「短期」與「長期」在此區分的是存取範圍。兩者都可以使用記憶體或資料庫作為儲存後端；資料能否在程式重啟後保留，取決於後端的持久化能力。官方範例分別提供記憶體與資料庫的做法，見 [Add and manage memory](https://docs.langchain.com/oss/python/langgraph/add-memory)。

### 1.2 短期記憶管理與長期記憶的分工

對話變長時，可以透過篩選、裁切或摘要，控制本次送入模型的訊息量。這些方法處理的是「目前對話要保留多少上下文」。

長期記憶則需要決定「哪些資訊值得在未來的其他對話繼續使用」。
- 例如，從對話中抽取 Alice 的語言偏好、興趣、工作、或態度，保存供其他 thread 取用，才建立了跨對話記憶。

## 二、設計長期記憶的兩個問題

設計長期記憶的兩個問題：

1. **要記住什麼類型的資訊？** 這會影響資料的內容、組織方式與使用方法。
2. **何時更新記憶？** 這會影響新資訊何時可用，以及使用者等待回答的時間。

人類記憶的分類可幫助理解 Agent 的長期記憶用途。

Semantic Memory（語意記憶）: 人對於事實與知識的瞭解而形成的記憶。對 Agent 來說，Semantic Memory 保存使用者的事實與偏好。
- e.g ., Alice 偏好英文回答、對科技與科學主題有興趣。

Episodic Memory（情節記憶）: 人對於過去事件與經驗的記憶。對 Agent 來說，Episodic Memory 保存過去的操作經驗。
- e.g ., 某次工具操作的輸入、回傳值與使用者修正。

Procedural Memory（程序記憶）: 人對於執行任務的方法與規則的記憶。對 Agent 來說，Procedural Memory 保存執行任務時使用的指令。
- e.g ., 撰寫社群貼文時的 system prompt。


這三種類型可以在同一個 Agent 中並存。接下來分別說明它們如何建立與使用。

## 三、Semantic Memory：保存事實與偏好

Semantic Memory 用來回答「我們已經知道什麼？」例如 Alice 的姓名、語言偏好與興趣。Agent 取回這些資訊後，可以調整回答內容。

下個問題，我們要決定如何組織這些事實。

從在認知心理學的觀點，大腦儲存某人記憶的方式，運作機制就像是在大腦裡為那個人建立、隨時更新一份 「記憶檔案（Memory Profile）」。

大腦不會像錄影機一樣記下對方說過的每一句話，而是自動將記憶轉化為關鍵特籤，組成一份結構化的 Profile：
- 基本欄位：名字、長相、聲音特徵。
- 行為特徵：他生氣時會抖腳、他笑起來很大聲。
- 偏好設定：他不吃香菜、他喜歡喝冰美式。

所以長期記憶是「分類後的標籤化資訊」

第二個特性，我們對一個人的記憶也是動態的。
- 原本對某位同事的 Profile 標籤是「嚴肅、難親近」。
- 但某天看到他溫柔地餵流浪貓，你的大腦就會立刻在心中那份 Profile 加上「反差萌、有愛心」的新註記，修正你對他的整體記憶。

大腦建立這份記憶 Profile 的終極目的，是為了讓我們在未來的互動中能做出預測。
- 例如: 當下次看到這位同事，你就會預測他可能會溫柔地對待流浪貓，而不是一如往常地嚴肅。

總結來說：我們對一個人的記憶，不是一堆散落的畫面，而是一本大腦自動幫他編寫的「動態人物分析檔案」。

應用到 Agent 的長期記憶，我們也可以用類似的方式，將使用者的資訊整理成一份 Profile，一份長期記憶檔案，使 Agent 能與使用者建立更個人化的互動。



### 3.1 Profile：保存同一個對象的語意資訊

我們可以用一個 Profile 來保存同一個使用者的語意資訊。

JSON 是一種常用的結構化資料格式，適合用來表示 Profile。

例如:  Agent 對 Alice 的 Profile 可以用以下 JSON 表示：

```json
{
  "name": "Alice",
  "age": 30,
  "preferences": {
    "language": "English",
    "topics": ["technology", "science"]
  }
}
```

更新 Profile 的方式是分析現有的對話歷史，找出新的資訊，合併到現有的 Profile 中。這個過程就像大腦在更新對某人的記憶一樣。

例如: 當 Alice 在後續對話說「以後請改用繁體中文」，系統可以把**舊 Profile 與新對話一起提供給 LLM**，讓模型產生更新後的資料。

![](img/26-Sep-17-06-20-26.png)


這次更新應把 `language` 改成 `Traditional Chinese`，並保留未變動的姓名、年齡與興趣。



### 3.2 Collection：將資訊拆成多份小文件

若是有相同的多個語意資訊，例如 Alice 的 TODO 清單、電影清單。
這類資訊的數量會隨時間變動。

此時，就適合使用 Collection 來保存。

Collection 是一份相同類型的多筆資料集合。每一筆資料可以是 JSON 文件，並且可以有不同的欄位。

例如 TODO 清單可以用 Collection 保存多個任務，每個任務是一份 JSON 文件：

```json
[
  {"task": "Buy groceries", "due_date": "2024-09-20"},
  {"task": "Finish project report", "due_date": "2024-09-25"},
  {"task": "Call mom", "due_date": "2024-09-22"}
]
```

Collection 容易逐筆擴充。文件數量增加後，系統需要選出與當前問題相關的記憶，並管理重複或過時的內容。

![](https://mintcdn.com/langchain-5e9cc07a/ybiAaBfoBvFquMDz/oss/images/update-list.png?w=2500&fit=max&auto=format&n=ybiAaBfoBvFquMDz&q=85&s=f8d229bd8bc606b6471b1619aed75be3)

### 3.3 如何選擇組織方式？

| 比較項目 | Profile | Collection |
|---|---|---|
| 應用情境 | 姓名、語言等固定欄位 | 持續累積的興趣、事實或活動紀錄 |
| 資料單位 | 一份集中整理的文件 | 多份範圍較小的文件 |
| 取回方式 | 一次取得整份資料 | 挑選相關文件 |
| 更新重點 | 整合新資訊並保留原有內容 | 判斷應新增、修改或移除哪一筆 |
| 主要挑戰 | 文件變大後較難維護 | 文件變多後較難檢索與整理 |

Profile 和 Collection 可以併行使用。Profile 保存固定欄位的資訊，Collection 保存持續累積的資訊。

## 四、Episodic Memory：保存過去的操作經驗

人類的 Episodic Memory 用來回答「過去遇到類似任務時，發生了什麼事？是如何完成的？」

對 Agent 來說，Episodic Memory 就是過去的執行任務的經驗。
它保存具體情境、Agent 的行動、執行結果，以及後續回饋。

In practice, episodic memories are often implemented through few-shot example prompting, where agents learn from past sequences to perform tasks correctly.

### 4.1 使用 「過去的執行案例」來表示過去經驗

將過去的操作案例保存下來，修正後成為未來任務的參考範例。

把數個參考範例放入提示中，讓模型學習過去的處理方式，成為 **few-shot leaning** 的一種形式。

案例內應有足夠的軌跡，讓模型知道錯誤發生在哪裡，以及使用者如何修正。


例如：以下的案例保存了「Agent 忽略工具結果而答錯」的經驗，並說明使用者如何修正。

```json
{
  "task": "查詢使用者本週的行事曆空檔，並安排 30 分鐘會議",
  "user_request": "請幫我找這週可以開會的時間。",
  "agent_action": {
    "tool": "calendar.search_events",
    "input": {
      "start_date": "2026-09-14",
      "end_date": "2026-09-18"
    },
    "result": [
      {
        "date": "2026-09-16",
        "busy_slots": ["09:00-10:00", "14:00-16:00"]
      }
    ]
  },
  "agent_response": "你在週三上午 9:30 可以開會。",
  "user_feedback": "9:30 到 10:00 已經被行事曆標示為忙碌，請依工具結果挑選完整空檔。",
  "corrected_response": "週三可安排的 30 分鐘會議時段包括 10:00-10:30、10:30-11:00，以及 13:00-13:30。",
  "lesson": "安排時間時，必須依據工具回傳的忙碌區間計算完整空檔，不能選擇與忙碌時段重疊的時間。"
}
```

這段經驗保留了「Agent 忽略工具結果而答錯」以及「使用者如何修正」的脈絡。在之後的類似任務中，系統可以把它作為示範，提醒模型依據該環境中的工具結果作答。



### 4.2 取回與使用的流程

```text
目前的任務
    ↓
找出相關的歷史操作案例
    ↓
將案例放入提示，呈現輸入、工具操作、結果與修正
    ↓
LLM 參考案例處理新任務
```

案例應提供足以理解行動與結果的資訊。

只保存「上次答錯了」，無法讓模型知道錯誤發生在哪一步；保留工具輸入、回傳值與使用者修正，才有可參考的操作脈絡。

## 五、Procedural Memory：保存執行任務的指令

人類的 Procedural Memory 是記憶執行工作的規則。

對應到  Agent，就是其  **system prompt** 的內容，它是模型處理任務時讀取的指令，可指定角色、操作方式與輸出要求。

一種有效改進 Agent 指令的方法是使用「反思」（Reflection）或後設提示（meta-prompting）。做法是將 Agent 目前的指令（例如 system prompt），連同近期對話或使用者明確提供的回饋，一併放入提示中。
接著，透過後設提示，使 Agent 根據這些輸入修訂自己的指令(系統提示詞)。這種方法特別適合難以預先明確定義指令的任務，因為它讓 Agent 能從互動中學習並調整。

![](https://mintcdn.com/langchain-5e9cc07a/ybiAaBfoBvFquMDz/oss/images/update-instructions.png?w=840&fit=max&auto=format&n=ybiAaBfoBvFquMDz&q=85&s=9115490b76daffe987e3867bc9176386)

### 例子：動態修改 system prompt 以改變 Agent 的回答風格

以協助撰寫社群貼文的 Agent 為例，可以看到「互動回饋如何轉成未來執行任務的規則」。
1. 原本的 system prompt
> 你是社群文案助理。請根據使用者提供的主題，撰寫吸引人的貼文。

Agent 根據這項指令產生貼文，但使用了大量驚嘆號，並在文末加入多個 hashtag。

2. 使用者提供回饋
> 語氣太誇張了。請寫得自然一點，不要使用驚嘆號，也不要加 hashtag。以後的貼文都照這個方式寫。

這段回饋指出了原本指令尚未明確規定的寫作要求。

3. 使用後設提示(Meta-prompt)修訂指令
>系統將「原本的 system prompt、剛才產生的貼文、使用者回饋」一起交給 LLM，並提供以下後設提示：
>請根據近期對話與使用者回饋，修訂目前的 system prompt。保留社群文案助理的角色，將使用者對未來貼文的要求整理成明確的寫作規則。只輸出修訂後的 system prompt。

LLM 可能產生以下新版指令：
> 你是社群文案助理。請根據使用者提供的主題撰寫貼文。語氣應自然、平實，避免誇張宣傳，不使用驚嘆號，也不加入 hashtag。

4. 保存新版指令，供後續任務使用
應用程式保存新版 system prompt，並在下一次撰寫貼文時載入。即使使用者開啟新的對話，Agent 也能依照這些規則撰寫。

這份持續保存、供後續任務使用的寫作指令，就是此例中的 Procedural Memory。後設提示的作用是要求 LLM 修訂指令；保存與載入新版指令則由應用程式負責。

## 六、何時更新長期記憶？

決定記憶內容後，還需要安排寫入時機。

有兩種更新方式 **Hot Path** 與 **Background** 兩種方式。

### 6.1 Hot Path：在本次請求的處理流程中更新

Hot Path 指每次互動完成後，Agent 立即更新長期記憶。

指使用者請求正在經過的主要處理流程。若記憶更新放在這條路徑上，系統會在處理本次互動時完成寫入。

不過，這種方式也帶來一些挑戰：
- 若 Agent 需要透過新的工具來決定哪些內容要寫入記憶，系統複雜度可能會提高。
- 此外，判斷哪些內容應儲存為記憶的推理過程，可能會影響 Agent 的回應延遲。
- 最後，Agent 必須同時處理記憶建立與其他職責，可能影響所建立記憶的數量與品質。

![](https://mintcdn.com/langchain-5e9cc07a/dL5Sn6Cmy9pwtY0V/oss/images/hot_path_vs_background.png?w=840&fit=max&auto=format&n=dL5Sn6Cmy9pwtY0V&q=85&s=1e763d0f2ee8aa4f5b302ad44bc19d2f)

### 6.2 Background：由背景工作另外更新

Background 將記憶整理交給另一個工作流程, 而不是由 Agent 在本次互動中完成。
主要流程先處理使用者的問題，背景流程再根據累積的互動建立或更新記憶。

例如，系統在一段對話結束後，整理其中新出現的興趣與偏好。使用者不必等待這次整理完成，才能收到當前回答。

這種方式可避免主要應用程式產生額外延遲，將應用程式邏輯與記憶管理分離，並讓 Agent 更專注於完成當前任務。此外，也能彈性安排建立記憶的時機，避免重複處理。

不過，這種方式也有其挑戰。必須審慎決定記憶寫入的頻率，因為更新太少可能讓其他 thread 無法取得新的脈絡。同樣地，何時觸發記憶建立也很重要。常見策略包括在一段時間後排程執行（若有新事件則重新排程）、使用 cron 排程，或由使用者或應用程式邏輯手動觸發。


### 官方文件

- LangChain Academy [Memory overview - Docs by LangChain](https://docs.langchain.com/oss/python/concepts/memory)
- [Memory overview](https://docs.langchain.com/oss/python/concepts/memory)：對照記憶類型與更新方式。
- [Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)：補充 Checkpointer 與 Store 的分工、namespace 與 key。
- [Add and manage memory](https://docs.langchain.com/oss/python/langgraph/add-memory)：補充記憶體與資料庫後端的使用方式。



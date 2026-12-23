
# AI Agent 開發課程大綱及講義索引

## Part I：LangChain Agent 開發


### 0: LangChain Agent 開發環境建置與 Python Notebook 使用

[VSCode IDE 開發環境建置與 Python Notebook 使用](setup/setup_vscode.md)

[建立第一個使用 OpenAI API 的 ipynb](setup/first_ipynb_openai_api.md)

### Module 1：Prompt Engineering 與工具呼叫設計

Lesson 1: System prompt design 
  - [Prompt Engineering](./prompt_engineering_tool_calling/prompt_eng.md)
  - [Prompt Engineering Guided Lab](https://github.com/hychen39/ai_agent_course_code/tree/main/labs/prompt_engineering/phone_service_guided_lab.ipynb)
  - Demo code: https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/prompt-engineer-tool-calls/prompt_engineering.ipynb
  - [補充: Pydantic model 與 Type Hint](./prompt_engineering_tool_calling/pydantic_model.md)

Lesson 2: [Tool Calling](./prompt_engineering_tool_calling/tool_calling.md)
    - [Demo](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/prompt-engineer-tool-calls/tool_call.ipynb)
    - [Guided Lab](https://github.com/hychen39/ai_agent_course_code/tree/main/labs/prompt_engineering/tool_calling_guided_lab.ipynb)

Lesson 3: Model Context Protocol (MCP)  
  - [Model Context Protocol (MCP)](./prompt_engineering_tool_calling/mcp_tool_service.md)
    - [Demo](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/prompt-engineer-tool-calls/mcp_deepwiki.ipynb)

###  Module 2：Memory 與 Agent 行為動態


Lesson 4: [Short-term memory (1)](./memory/memory_1.md)
    - [Demo: Use short-term memory in Agent](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/memory/memory.ipynb)
    - [Guided Lab](https://github.com/hychen39/ai_agent_course_code/tree/main/labs/memory/short_term_memory_guided_lab_student.ipynb)
  
Lesson 5: [Short-term memory (2)](./memory/memory_2.md)
    - [Demo: Customized memory schema](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/memory/memory_customize.ipynb)
    - [CRM Chatbot with Authorization Check](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/memory/crm_chatbot_autho_check.ipynb)
    - [Guided Lab](https://github.com/hychen39/ai_agent_course_code/tree/main/labs/memory/custom_state_guided_lab_student.ipynb)

 
Lesson 6:[Long-term memory (1)](./memory/memory_store_1.md)
    - [Memory Store 的基本操作方法](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/memory/memory_store_basic_op.ipynb)
    - [實作 1: 儲存及套用使用者的偏好](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/memory/memory_store_case_study_1.ipynb)
    - [Guided Lab: Python 學習助理與 Memory Store](https://github.com/hychen39/ai_agent_course_code/tree/main/labs/memory/memory_store_guided_lab_1_student.ipynb)
  
Lesson 7: [Long-term memory (2)](./memory/memory_store_2.md)
    - [實作 2: 使用 Tool 保存及讀取 ERP 工作備忘錄](notebooks/memory/memory_store_case_study_1.ipynb)
    - 補充: [Python 泛型(Generic)程式設計](./memory/Python_Generics_Introduction.md)

### Module 3：Agent 協作與人機互動設計

Lesson 8: [Multi-Agent systems](agent_collab/multi_agents.md)
  - [Case Study: 採購單 B2048 送審前檢查](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/multi-agents/case-study.ipynb)

Lesson 9: [Human in the Loop (1)](human-in-the-loop/human-loop_1.md)

Lesson 10: [Human in the Loop (2)](human-in-the-loop/human-loop_2.md)
    - [追問-中斷-繼續 動態流程展示](human-in-the-loop/agent-flow-simulator.html)
  - [Demo - inquiry-helper](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/human-in-the-loop/inquiry-helper.ipynb)

Lesson 11: Agent Chat UI 
  - [Agent UI：使用 LangSmith Studio 與 Agent Chat UI 測試 Agent](./agent_UI/agent_ui.md)
  - [Agent UI Guided Lab (.zip)](./agent_UI/agent-ui-lab.zip)

### Module 4：Agent 觀測與除錯

Lesson 12: LangSmith 簡介
  - [LangSmith 入門](./lang-smith/langsmith_intro.md)
  - [案例：LangSlice 披薩訂餐 Agent](./lang-smith/case-LangSlice-Agent.md)
    - [Guided Lab: 執行 LangSlice Agent 並使用 LangSmith Studio 觀察](lang-smith/guided_lab.md)

Lesson 13: [使用 LangSmith Tracing 觀察 Agent 執行流程 (Tracing)](./lang-smith/tracing.md) 

Lesson 14: [使用 LangSmith Trace 與 Studio 除錯 (Debugging)](./lang-smith/debugging.md)

Lesson 15: [Dataset and the off-line evaluation](./lang-smith/test-dataset-offline-evaluation.md)
    - [Demo: Code Evaluator](https://github.com/hychen39/langslice-pizza-agent/tree/main/langgraph-agent/demo/code-evaluator.ipynb)
    - [補充: 檢查訂單配料庫存程式說明](./lang-smith/ingredient-stock-evaluator.md)
    - [補充: 人工標註與合成案例](./lang-smith/dataset-annotation-and-synthetic-examples.md)
    - [Guided Lab：匯入 Trace 並建立 Dataset Examples](./lang-smith/trace_to_dataset_guided_lab.md)
  
Lesson 16: [Experiment](./lang-smith/experiment.md)

Lesson 17: [LLM-as-a-judge Evaluator](./lang-smith/llm_as_judge_evaluator.md)
    - [Demo: 使用 LLM-as-a-judge Evaluator 判斷 Agent 是否有追問使用者](https://github.com/hychen39/langslice-pizza-agent/tree/main/langgraph-agent/demo/llm-as-judge.ipynb)
  


## Part II：LangGraph Agentic Workflow 設計

### Module 1. Introduction to LangGraph

- Lesson 1: [Motivation: why the LangGraph](2_langgraph/intro_langgraph/graph_motivation.md)
- Lesson 2: [State, Node, Edge: Creating a simple graph](2_langgraph/intro_langgraph/simple_graph.md)
  - [Guided Lab: 客服訊息分流 ](https://github.com/hychen39/ai_agent_course_code/tree/main/labs/intro_langgraph/simple_graph_guided_lab_student.ipynb)
- Lesson 3: [Message State and Tool Node](2_langgraph/intro_langgraph/message_state_tool_node.md)
- Lesson 4: [Agent with memory](2_langgraph/intro_langgraph/agent_with_memory.md)  


###  Module 2. State and Memory Management

- State schema & reducer  
  - Lesson 5: [State schema design](2_langgraph/state_memory_mgt/state_schema.md)
    - [Demo notebook](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/lg-state-schema/state_schema.ipynb)
  - Lesson 6 [Reducer: state update function](2_langgraph/state_memory_mgt/reducer.md)   
    - [Demo notebook](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/lg-state-schema/reducer.ipynb)
- Lesson 7: [Multiple schemas](2_langgraph/state_memory_mgt/multiple-schemas.md)  
  - [Demo notebook](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/lg-state-schema/private_overall_schemas.ipynb)
- Message trimming / filtering / summarizing (視進度選擇性授課)

### Module 3. Human in the Loop

- Lesson 8: [LangGraph 人工介入: 靜態與動態中斷點](2_langgraph/human-in-the-loop/static-and-dynamic-breakpoints.md)
  - [Demo: Static breakpoints](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/lg-human-in-the-loop/static-breaks.ipynb)
  - [Demo: Dynamic breakpoints - A quick example](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/lg-human-in-the-loop/dynamic-interrupts-quick-example.ipynb)
  - [Demo: Dynamic breakpoints](https://github.com/hychen39/ai_agent_course_code/tree/main/notebooks/lg-human-in-the-loop/dynamic-interrupts.ipynb
- Streaming (視進度選擇性授課)

 
### Module 4. Long-term Memory Engineering (視進度選擇性授課)

- [Long-term memory concepts](2_langgraph/memory-engineering/long-term-memory-concept.md)
- [Long-term memory: Profile](2_langgraph/memory-engineering/long-term-memory-concept.md)
- [Using hot-path to update profiles](2_langgraph/memory-engineering/hot-path-profile.md)
- [Long-term memory: Collection](2_langgraph/memory-engineering/collection_of_memory_schema.md)
- [Using hot-path to update collections](2_langgraph/memory-engineering/hot-path-collection.md)
- Save & retrieve long-term memory  
- Complex schema (profile)  
- Collection of profiles  
- TrustCall library  

### Module 5. Capstone Project: Agentic Workflow (視進度選擇性授課)
 
- Parallelization  
- Sub-graph  
- Map-reduce 
- Research Assistant
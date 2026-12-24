# Generative AI using LangChain (with Google Gemini)

Hands-on notebooks and end-to-end projects built while completing the **CampusX Generative AI using LangChain** curriculum, adapted for **Google Colab** and **Gemini (`gemini-3.5-flash-lite` & `gemini-embedding-001`)**.

## Repository Structure

### 1. Models & Prompts (`01-models-and-prompts/`)
- [x] `01_chat_and_embedding_models.ipynb` — Initializing Gemini chat models and generating vector embeddings.
- [x] `02_prompts_and_chat_history.ipynb` — Reusable `ChatPromptTemplate`, `MessagesPlaceholder`, and multi-turn chat history loops.

### 2. Structured Output & Output Parsers (`02-structured-output-and-parsers/`)
- [x] `01_with_structured_output.ipynb` — Enforcing schemas with `with_structured_output()` using `TypedDict`, `Pydantic`, and `JSON Schema`.
- [x] `02_output_parsers.ipynb` — Parsing LLM responses using `StrOutputParser`, `JsonOutputParser`, `StructuredOutputParser`, and `PydanticOutputParser`.

### 3. Chains & Runnables (`03-chains-and-runnables/`)
- [x] `01_chains_in_langchain.ipynb` — Simple, Sequential, Parallel (`RunnableParallel`), and Conditional (`RunnableBranch`) chains.
- [x] `02_why_runnables_exist.ipynb` — Custom `Runnable` and `RunnableConnector` implementation built from scratch in Python.
- [x] `03_runnable_primitives.ipynb` — Composing LCEL workflows with `RunnableSequence`, `RunnableParallel`, `RunnablePassthrough`, `RunnableLambda`, and `RunnableBranch`.

### 4. RAG Components (`04-rag-components/`)
- [x] `01_document_loaders.ipynb` — Loading data with `TextLoader`, `PyPDFLoader`, `DirectoryLoader`, `WebBaseLoader`, and `CSVLoader`.
- [x] `02_text_splitters.ipynb` — Chunking strategies with `CharacterTextSplitter`, `RecursiveCharacterTextSplitter`, language-aware code splitting, and `SemanticChunker`.
- [x] `03_vector_stores.ipynb` — Storing, querying, filtering, updating, and deleting embeddings in `Chroma`.
- [x] `04_retrievers.ipynb` — `WikipediaRetriever`, Vector Store Retriever, MMR, `MultiQueryRetriever`, and `ContextualCompressionRetriever`.

### 5. End-to-End RAG & Agents (`05-end-to-end-rag-and-agents/`)
- [x] `01_youtube_rag_chatbot.ipynb` — Full RAG pipeline chatting with YouTube transcripts using `youtube-transcript-api`, `FAISS`, and LCEL.
- [x] `02_tools_in_langchain.ipynb` — Built-in tools (`DuckDuckGoSearchRun`, `ShellTool`), custom tools (`@tool`, `StructuredTool`, `BaseTool`), and Toolkits.
- [x] `03_tool_calling_in_langchain.ipynb` — Tool binding (`bind_tools`), `ToolMessage` execution loops, `InjectedToolArg`, and a live Currency Converter.
- [x] `04_ai_agents_in_langchain.ipynb` — Autonomous multi-step ReAct agents using classic `AgentExecutor` and modern `LangGraph`.

## Tech Stack
* **Framework:** LangChain, LangChain Classic, LangGraph
* **Models:** Google Gemini (`gemini-3.5-flash-lite` & `gemini-embedding-001`)
* **Vector Databases:** FAISS & ChromaDB
* **Environment:** Google Colab (using Colab Secrets for `GEMINI_API_KEY`)

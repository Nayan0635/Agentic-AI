# 🤖 Agentic AI Learning Repository

hands-on repository documenting my learning journey through the Agentic AI course from Ejob India. It contains practical exercises, implementations, and experiments covering Agentic AI, LLM applications, RAG, MCP, and little bit of Machine Learning

This repository contains practical experiments, course implementations, and code exploring how AI agents interact with tools, databases, APIs, and external information sources.

## 🧭 What I'm Exploring

- **Agentic AI:** Building AI agents, tool calling, database agents, and multi-step workflows.
- **LangChain:** Working with prompts, models, tools, agent creation, and integrations.
- **RAG:** Exploring embeddings, vector databases, document loading, retrieval, and question-answering systems.
- **MCP:** Understanding the Model Context Protocol through servers, clients, tools, and RAG integrations.
- **AI Applications:** Experimenting with APIs, Streamlit, document analysis, email automation, and multimodal AI.
- **Machine Learning:** Practising classification, regression, and clustering algorithms.

## 🛠️ Technologies & Tools

| Category | Technologies |
|---|---|
| Languages | Python, C++ |
| AI & LLM Frameworks | LangChain, CrewAI |
| LLM Providers | OpenAI, Google Gemini, NVIDIA, Cerebras |
| RAG & Vector Stores | FAISS, ChromaDB |
| Protocols & Integrations | MCP, REST APIs |
| Databases | SQLite |
| Machine Learning | Scikit-learn, NumPy, Pandas, Matplotlib |
| Application Development | Streamlit |
| Tools | Git, GitHub, VS Code, Antigravity |

*Technologies listed reflect tools explored across the repository; not every technology is used in every module.*

## 📚 Learning Roadmap

### 1. Agentic AI & LangChain

Exploring how LLMs can use tools and interact with external systems.

| Directory | Topics |
|---|---|
| `18. creating Baisc ChatBot` | Building basic LLM-powered chatbots |
| `19. creating agent` | Creating agents with different LLM providers |
| `20. database agent` | Natural-language database interaction |
| `21. Assignment` | Agent tools and database integration |
| `22. Langchain` | LangChain fundamentals |
| `23. Langchain tool calling` | Tool calling with multiple LLM providers |
| `24. Langchain -DB OPs` | Database operations with LangChain |
| `25. send mail` | Email automation |
| `26. Document analysis` | Document analysis |
| `26. turn on Camera` | Multimodal and vision-based agent experiments |
| `27. Github Repository analysis` | GitHub repository analysis |
| `27. YouTube Video Analysis` | YouTube content analysis |

### 2. Retrieval-Augmented Generation (RAG)

Learning how to connect language models with external knowledge using document processing, embeddings, and vector databases.

| Directory | Topics |
|---|---|
| `32. RAG intro` | Introduction to RAG |
| `33. RAG with FAISS` | Vector embeddings and FAISS |
| `33. _tutorial` | Document and data-based agent experiments |
| `34. RAG with ChromaDB` | ChromaDB-based RAG implementation |

### 3. Model Context Protocol (MCP)

Exploring how AI applications can communicate with external tools and services through MCP.

| Directory | Topics |
|---|---|
| `35. MCP intro` | MCP server, client, and tool fundamentals |
| `36. RAG MCP` | Connecting RAG functionality with MCP |

### 4. AI Applications & Framework Experiments

| Directory | Topics |
|---|---|
| `30. Antigravity Intro` | Agent and tool experiments |
| `30. antiGravityDBAgent` | Database agent implementation |
| `37. crewAIDBDemo` | CrewAI and database experiments |
| `38. AIAPI` | API-based AI application |

### 5. Machine Learning

Exploring fundamental machine learning algorithms through practical implementations.

| Directory | Topics |
|---|---|
| `40. ML intro` | Introduction to Machine Learning |
| `41. decisiontree classifier` | Decision Tree classification |
| `42. LinearRegressionDemo1` | Linear Regression |
| `42. demo 2` | Additional regression experiments |
| `43. K-Means Clustering` | K-Means clustering |

### 6. Programming Foundations

The repository originally started with programming fundamentals. These topics provide the foundation for the later AI and software development experiments.

- C++ fundamentals
- Python syntax, data structures, and functions
- Object-Oriented Programming and inheritance
- SQLite and database operations
- Streamlit basics
- REST API fundamentals

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/Nayan0635/Agentic-AI.git
cd Agentic-AI
```

Create a virtual environment for the module you want to explore:

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

Install the dependencies required by that particular module. Different experiments may use different packages and API providers.

## 🔐 Environment Variables

Some modules require API keys from their respective LLM providers.

Create a `.env` file in the relevant module directory and add the required credentials:

```env
OPENAI_API_KEY=your_api_key
GEMINI_API_KEY=your_api_key
```

Use the environment variable names expected by the individual module.

**Never commit API keys, passwords, or other sensitive credentials to GitHub.**

## 🎯 Purpose

This repository is a record of continuous learning through code.

The focus is on understanding concepts by implementing them, experimenting with different tools and frameworks, and gradually building more capable AI-powered applications.

## 📄 License

This repository is distributed under the MIT License.
 <div align="center">

# 🤖 Mavrix

### A Local AI Assistant Built with Python and Ollama

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-black?style=for-the-badge&logo=ollama)
![MCP](https://img.shields.io/badge/MCP-Integration-purple?style=for-the-badge)
![AI](https://img.shields.io/badge/AI-Agent-green?style=for-the-badge)

</div>

---

## 🚀 About Mavrix

**Mavrix** is a personal AI assistant developed using Python and Ollama. It uses a locally running Large Language Model (LLM) to understand user questions and provide helpful responses.

The main goal of this project is to explore how AI agents work, how they use external tools, and how they can retrieve information from custom documents.

Mavrix supports conversation history, tool calling, MCP integration, and Retrieval-Augmented Generation (RAG).

## ✨ Features

- **Local AI Model:** Runs AI models locally using Ollama.
- **Conversation Memory:** Maintains conversation history and saves chats for future use.
- **Tool Calling:** Uses Python functions to perform different tasks.
- **MCP Integration:** Connects with external tools through the Model Context Protocol.
- **Agentic Workflow:** Can perform multiple tool calls to complete a task.
- **RAG (Retrieval-Augmented Generation):** Retrieves relevant information from custom documents.
- **Knowledge Base:** Answers questions using stored documents and provides source references.
- **Streaming Responses:** Displays responses as they are generated.
- **Debug Mode:** Shows the steps performed by the assistant.
- **ChromaDB Example:** Demonstrates storing and searching vector embeddings.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Ollama | Running local AI models |
| Qwen3 | Language model |
| OpenAI-compatible API | Communication with the model |
| FastMCP | MCP client and server integration |
| ChromaDB | Vector database experimentation |
| Embeddings | Document representation and similarity search |
| JSON | Conversation and data storage |

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10 or above
- [Ollama](https://ollama.com/download)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Raunak-Sarkar/Mavrix.git
cd Mavrix
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Download the required Ollama models

```bash
ollama pull qwen3:1.7b
ollama pull nomic-embed-text
```

Make sure Ollama is running on your system.

### 5. Configure environment variables

Create a `.env` file in the project directory and configure the required settings.

Use `.env.example` as a reference if available.

### 6. Run Mavrix

```bash
python simple_ai_assistant.py
```

## 💡 Example Questions

You can try asking Mavrix questions such as:

- What is the current time?
- What is the weather in my city?
- Explain the company's leave policy.
- What is the root cause of a particular incident?
- Find information from my knowledge base.

## 🎯 Learning Outcomes

While developing Mavrix, I explored:

- Building an AI assistant using Python.
- Understanding LLMs and local model execution.
- Implementing function calling and multi-step tool execution.
- Working with Model Context Protocol (MCP).
- Understanding RAG and vector embeddings.
- Managing conversation history and persistent storage.
- Connecting different components to build an AI agent.

## 🔮 Future Improvements

- Add more useful tools and integrations.
- Improve long-term memory.
- Build a user-friendly graphical interface.
- Improve document retrieval and response accuracy.
- Explore more advanced agentic AI capabilities.

---

<div align="center">

**Developed by [Raunak Sarkar](https://github.com/Raunak-Sarkar)**

*Learning, Building, and Exploring AI.*

</div>

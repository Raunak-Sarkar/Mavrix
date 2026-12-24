
# Mavrix 🤖

**Mavrix** is a local AI assistant built from scratch using Python. It connects to a local model running on **Ollama**, so you don't need any paid API keys or heavy frameworks to run it.

I built this project to learn how AI agents work under the hood — including memory, tool calling, document searching (RAG), and connecting to external servers (MCP).

## ✨ Key Features

- **Runs Locally:** Uses Ollama via an OpenAI-compatible API, keeping everything free and private on your machine.
- **Conversation Memory:** Remembers your chat history during a session and saves every chat as a JSON file so you can close the app and continue later.
- **Chat Commands:** Includes simple built-in commands like `/new` (start fresh), `/chats` (view saved chats), and `/resume` (continue an old chat).
- **Real-Time Streaming:** Prints answers word-by-word as the AI generates them. You can also press `Ctrl+C` to stop a response anytime.
- **Local Tool Calling:** Can run Python functions (like checking the weather) directly from your code and handle multiple tool steps safely.
- **Answer from Your Documents (RAG):** Searches your own text documents to answer questions accurately, cites the exact source, and tells you if it doesn't know the answer.
- **MCP Support:** Connects to a separate utility server using the Model Context Protocol (MCP) to use extra tools like getting the current time or user's city.

## 🛠️ Tools It Can Use

Mavrix uses a mix of local Python functions and external MCP tools:

### Local Tools
- `get_city_weather` — Gets the weather for a city.
- `search_knowledge_base` — Searches your local documents for relevant information.

### MCP Tools
- `get_current_time` — Gets the current time.
- `get_user_city` — Finds the user's city.

## 💻 Tech Stack

- **Python** — Core programming language.
- **Ollama** — Runs local AI models and embeddings.
- **FastMCP** — Builds and connects MCP tool servers.
- **JSON** — Stores chat history and vector data locally.

## 🚀 How to Run

### Prerequisites

1. Install [Python](https://www.python.org/downloads/).
2. Install [Ollama](https://ollama.com/).
3. Make sure Ollama is installed and running on your computer.
4. Pull the model required by your project.

### Installation & Usage

1. Clone the repository:

   ```bash
   git clone <your-repository-url>
   ```

2. Navigate to the project directory:

   ```bash
   cd Mavrix
   ```

3. Run the assistant:

   ```bash
   python simple_ai_assistant.py
   ```

4. Start chatting with Mavrix!

## 💬 Available Chat Commands

| Command | Description |
|---------|-------------|
| `/new` | Start a new conversation. |
| `/chats` | View previously saved conversations. |
| `/resume` | Resume an existing conversation. |

## 🔒 Privacy

Mavrix runs using a locally hosted Ollama model. Your conversations and local documents stay on your machine, subject to any external services or tools you configure.

## 📌 Project Goals

This project was built to understand the fundamentals of AI agents by implementing core functionality from scratch:

- Conversation management and memory.
- Tool calling and execution.
- Retrieval-Augmented Generation (RAG).
- Model Context Protocol (MCP) integration.
- Streaming responses from local language models.

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

Feel free to fork the repository, open an issue, or submit a pull request.

## 📄 License

Add your preferred license here (e.g., MIT License).

---

**Built with ❤️ using Python and Ollama.**

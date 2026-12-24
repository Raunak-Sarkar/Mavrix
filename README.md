Mavrix

Mavrix is a local AI assistant built from scratch using Python. It connects to a local model running on Ollama, so you don't need any paid API keys or heavy frameworks to run it.

I built this project to learn how AI agents work under the hood—including memory, tool calling, document searching (RAG), and connecting to external servers (MCP).

Key Features

Runs Locally: Uses Ollama via an OpenAI-compatible API, keeping everything free and private on your machine.

Conversation Memory: Remembers your chat history during a session and saves every chat as a JSON file so you can close the app and continue later.

Chat Commands: Includes simple built-in commands like /new (start fresh), /chats (view saved chats), and /resume (continue an old chat).

Real-Time Streaming: Prints answers word-by-word as the AI generates them. You can also press Ctrl+C to stop a response anytime.

Local Tool Calling: Can run Python functions (like checking the weather) directly from your code and handle multiple tool steps safely.

Answer from Your Documents (RAG): Searches your own text documents to answer questions accurately, cites the exact source, and tells you if it doesn't know the answer.

MCP Support: Connects to a separate utility server using the Model Context Protocol (MCP) to use extra tools like getting the current time or user's city.

Tools It Can Use

Mavrix uses a mix of local Python functions and external MCP tools:

Local Tools: Getting the weather (get_city_weather) and searching your documents (search_knowledge_base).

MCP Tools: Getting the current time (get_current_time) and finding the user's city (get_user_city).

Tech Used

Python

Ollama (for local AI models and embeddings)

FastMCP (for building and connecting MCP tool servers)

JSON (for saving chat history and vector data locally)

How to Run

Make sure Ollama is installed and running on your computer.

Open your terminal inside the Mavrix folder.

Run the main assistant script:

python simple_ai_assistant.py


Start chatting!

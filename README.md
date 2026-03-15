# 💬 LLM Chat Studio

---

## 📌 Project Description

**LLM Chat Studio** is a clean, dark-themed multi-provider AI chat application that lets you converse with leading large language models from **OpenAI**, **Groq**, and **Google** — all from a single interface.

Switch between providers and models instantly from the sidebar, with no restart needed.

The system supports:

- 🤖 Conversational AI with OpenAI models (GPT-5 Nano, GPT-5 Mini)
- ⚡ Ultra-fast inference with Groq (LLaMA 3.3 70B)
- 🌐 Google Gemini models (Gemini 2.5 Flash)

---

## 🎯 Objective of the Application

The main objective is to provide a unified chat interface that:

- Accepts natural language prompts
- Routes requests to the selected AI provider and model
- Displays responses in a clean, readable chat format
- Maintains full conversation history within the session
- Allows easy provider and model switching via sidebar

---

## 🛠 Tools and Technologies Used

| Tool / Library | Purpose |
|---|---|
| Python | Programming Language |
| FastAPI | Backend REST API Server |
| Uvicorn | ASGI Server |
| Streamlit | Frontend Chat UI |
| OpenAI SDK | GPT model API calls |
| Groq SDK | LLaMA model API calls |
| Google GenAI SDK | Gemini model API calls |
| Pydantic | Data validation and settings |
| Docker | Containerization |
| Docker Compose | Multi-service orchestration |
| uv | Python package management |

---

## 🚀 Project Preview

###  Chat Interface
![Chat Interface](assets/chat-ui.png)

---

###  Docker Build — Success
![Docker Build](assets/docker-build.png)

---

###  Docker Desktop — Containers Running
![Docker Running](assets/docker-running.png)

---

###  Provider Selection — Sidebar
![Sidebar Settings](assets/sidebar-settings.png)

---

###  Chat Response — Groq / LLaMA 3.3 70B
![Chat Response](assets/chat-response.png)

---

## ⚙️ How the System Works

```
User Prompt
    ↓
Streamlit UI (chat_studio)
    ↓
POST /chat → FastAPI Backend (api)
    ↓
┌─────────────────────────────────┐
│  OpenAI  │   Groq   │  Google   │
└─────────────────────────────────┘
    ↓            ↓          ↓
  GPT-5       LLaMA 3.3   Gemini
    ↓            ↓          ↓
         Text Response
              ↓
       Display in Chat UI
```

---

## 🗂 Project Structure

```
llm-chat-studio/
│
├── apps/
│   ├── api/
│   │   ├── src/api/
│   │   │   ├── app.py           # FastAPI routes & LLM logic
│   │   │   └── core/
│   │   │       └── config.py    # API keys config
│   │   ├── Dockerfile
│   │   └── pyproject.toml
│   │
│   └── chat_studio/
│       ├── src/chat_studio/
│       │   ├── app.py           # Streamlit chat UI
│       │   └── core/
│       │       └── config.py    # API URL config
│       ├── Dockerfile
│       └── pyproject.toml
│
├── notebooks/
│   └── llm-apis/
│       └── 01-llm-apis.ipynb    # Provider API examples
│
├── docker-compose.yml
├── pyproject.toml
├── Makefile
└── .env
```

---

## ⚙ Installation Steps

### Step 1: Clone the Repository

```bash
git clone https://github.com/anusha-sundaramurthi/llm-chat-studio.git
```

### Step 2: Go to the project folder

```bash
cd llm-chat-studio
```

### Step 3: Install uv (if not already installed)

```bash
pip install uv
```

### Step 4: Set up environment variables

Create a `.env` file in the root folder:

```
OPENAI_API_KEY=your_openai_key_here
GROQ_API_KEY=your_groq_key_here
GOOGLE_API_KEY=your_google_key_here
```

### Step 5: Make sure Docker Desktop is running

Download from https://www.docker.com/ if not installed.

---

## ▶ How to Run

### Option 1 — Using Make

```bash
make run-docker-compose
```

### Option 2 — Manual

```bash
uv lock
docker compose up --build
```

Open in browser:

```
http://localhost:8501
```

API docs available at:

```
http://localhost:8000/docs
```

---

##  Project Features

✅ Multi-provider support — OpenAI, Groq, Google  
✅ Model selection per provider from the sidebar  
✅ Full conversation history maintained in session  
✅ Dark-themed responsive UI  
✅ FastAPI backend with clean REST endpoint  
✅ Dockerized — runs with a single command  
✅ Environment-based API key management  
✅ Error handling for connection and timeout issues  

---

##  AI Models Supported

| Provider | Model | Notes |
|---|---|---|
| OpenAI | `gpt-5-nano` | Fast, lightweight |
| OpenAI | `gpt-5-mini` | Balanced performance |
| Groq | `llama-3.3-70b-versatile` | Ultra-fast inference |
| Google | `gemini-2.5-flash` | Multimodal capable |

---

## 🏗 Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        Your Browser                         │
│                       localhost:8501                        │
└───────────────────────────┬─────────────────────────────────┘
                            │ User prompt via Streamlit UI
                            ▼
┌─────────────────────────────────────────────────────────────┐
│           chat_studio  (Streamlit — port 8501)              │
│                                                             │
│  • Renders chat messages                                    │
│  • Sidebar: provider & model selection                      │
│  • Sends POST /chat to FastAPI backend                      │
└───────────────────────────┬─────────────────────────────────┘
                            │ POST http://api:8000/chat
                            ▼
┌─────────────────────────────────────────────────────────────┐
│               api  (FastAPI — port 8000)                    │
│                                                             │
│  run_llm(provider, model_name, messages)                    │
│       │                                                     │
│       ├── "OpenAI"  → OpenAI client  → GPT response        │
│       ├── "Groq"    → Groq client    → LLaMA response      │
│       └── "Google"  → GenAI client   → Gemini response     │
│                                                             │
│  Returns: { message: "..." }                                │
└─────────────────────────────────────────────────────────────┘
```

---

## 🐛 Troubleshooting

**`uv lock` gives "Access is denied" error**  
→ The file may be locked by OneDrive or another process. Pause OneDrive sync, or move the project outside OneDrive to a path like `C:\Projects\llm-chat-studio`.

**Docker build fails with "Missing workspace member"**  
→ The `uv.lock` file is outdated. Run `uv lock` first, then `docker compose up --build`.

**Chat returns no response or connection error**  
→ Make sure Docker Desktop is running and both containers (`chat-studio` and `api`) are up. Check `docker ps`.

**"Invalid API Key" error**  
→ Check your `.env` file — make sure all three keys are set correctly with no extra spaces.

**Container starts but UI is blank**  
→ Wait 5–10 seconds after `docker compose up` and refresh. Streamlit takes a moment to initialize.

---

## 👨‍💻 Author

**Name:** *Anusha Sundaramurthi*

**Project:** LLM Chat Studio — Multi-Provider AI Chat Interface

---

## 📌 GitHub Repository

```
https://github.com/anusha-sundaramurthi/llm-chat-studio
```

---

##  Conclusion

LLM Chat Studio demonstrates a clean, production-ready approach to building a **multi-provider AI chat application** using FastAPI and Streamlit, containerized with Docker for easy deployment. It serves as a solid foundation for extending into agents, RAG pipelines, or more advanced AI workflows.
# 🧭 RepoSense — Chat With Any Codebase

> An AI assistant that answers questions about a GitHub project by combining **document retrieval (RAG)**, **conversation memory**, and **live GitHub data**, built up in three stages so you can see how each idea adds capability.

The demo knowledge base is the [FastAPI](https://github.com/tiangolo/fastapi) repository. Everything runs on free tools: embeddings are computed locally on your CPU, and chat responses come from the free tier of the Groq API.

---

## 📑 Table of Contents

1. [Why this project](#-why-this-project)
2. [The three stages](#-the-three-stages)
3. [How it works](#-how-it-works)
4. [Tech stack](#-tech-stack)
5. [Project structure](#-project-structure)
6. [Getting started](#-getting-started)
7. [Running it](#-running-it)
8. [Web interface](#-web-interface)
9. [API reference](#-api-reference)
10. [Configuration](#-configuration)
11. [Example questions](#-example-questions)
12. [Troubleshooting](#-troubleshooting)
13. [Roadmap](#-roadmap)
14. [Team](#-team)

---

## 💡 Why this project

Reading an unfamiliar repository is slow. The answer you need might be in the docs, in an open issue, in a pull request, or in the file tree, and a plain LLM knows none of that reliably.

This project shows how to close that gap step by step:

| Limitation of a plain chatbot | How we fix it |
|---|---|
| It doesn't know the project's docs | Retrieve relevant chunks and add them to the prompt (**RAG**) |
| It forgets what you just asked | Add a rolling conversation buffer (**memory**) |
| It can't see live issues, PRs or stars | Give an agent **tools** that call the GitHub API |

---

## 🪜 The three stages

Each stage is a standalone script that builds on the one before it.

### Stage 1: Pure RAG (`rag_assistant.py`)
Hand-built retrieval pipeline with no framework: chunk text → embed with `all-MiniLM-L6-v2` → store in a **FAISS** index → fetch the top 4 matches → send them to Groq with the question. The index is saved to `faiss_store/`, so later runs start instantly.

*Limits:* no memory, no live data. This is intentional, and it motivates stage 2.

### Stage 2: RAG + LangChain (`rag_langchain_assistant.py`)
Downloads nine FastAPI documentation pages (README, CONTRIBUTING, features, tutorial pages, deployment), splits them with `RecursiveCharacterTextSplitter`, and stores them in **Chroma**. A `ConversationalRetrievalChain` with a 5-turn memory window means follow-ups like *"show me an example"* now work.

*Limits:* still only knows what was indexed.

### Stage 3: Agent + live GitHub tools (`rag_mcp_assistant.py`)
An agent chooses between five tools by reading their descriptions, which is the same idea behind MCP (Model Context Protocol):

| Tool | Source | Purpose |
|---|---|---|
| `search_fastapi_docs` | Chroma (local) | Documentation Q&A |
| `search_github_issues` | GitHub API | Find open issues |
| `search_github_prs` | GitHub API | Find open pull requests |
| `browse_repo_files` | GitHub API | Explore the file tree |
| `get_repo_stats` | GitHub API | Stars, forks and similar stats |

Because tools describe themselves, you can add a new one without touching the agent logic.

---

## ⚙️ How it works

```
Stage 1   Question → embed → FAISS search → top-K chunks → prompt → Groq → answer

Stage 2   Question → LangChain chain ──► Chroma retriever
                          │                    │
                          └── chat memory ◄────┘ → prompt → Groq → answer

Stage 3   Question → Agent ──► reads tool descriptions ──► picks tool(s)
                                 ├─ docs search   (Chroma)
                                 ├─ issues        (GitHub API)
                                 ├─ pull requests (GitHub API)
                                 ├─ file browser  (GitHub API)
                                 └─ repo stats    (GitHub API)
                              ──► combines results → answer
```

**Chunking defaults:** 500 characters per chunk, 50 overlap, top-4 retrieval.

---

## 🧰 Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3 |
| Embeddings | `sentence-transformers` · `all-MiniLM-L6-v2` (local, ~90 MB, downloaded once) |
| Vector stores | FAISS (stage 1) · Chroma (stages 2–3) |
| Orchestration | LangChain |
| LLM | Groq API (free tier) |
| Backend | FastAPI + Uvicorn + Server-Sent Events (`sse-starlette`) |
| Frontend | Single-file HTML/CSS/JS (`index.html`) |
| Live data | GitHub REST API |

---

## 🗂 Project structure

```
.
├── rag_assistant.py             # Stage 1 – raw RAG with FAISS
├── rag_langchain_assistant.py   # Stage 2 – LangChain + Chroma + memory
├── rag_mcp_assistant.py         # Stage 3 – tool-using agent + GitHub API
├── server.py                    # FastAPI server exposing any stage over HTTP
├── index.html                   # Browser chat UI
├── requirements.txt
├── env.example                  # Template for your .env file
└── README.md
```

Folders created at runtime: `faiss_store/` (stage 1) and `chroma_db/` (stages 2–3).

---

## 🚀 Getting started

**Prerequisites:** Python 3.9+ and a free [Groq API key](https://console.groq.com) (no credit card required).

```bash
# 1. Clone
git clone https://github.com/nidhi-ii24/Github-Repo-Assistant.git
cd Github-Repo-Assistant

# 2. Virtual environment
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows

# 3. Dependencies
pip install -r requirements.txt

# 4. Environment variables
cp env.example .env             # Windows: copy env.example .env
```

Open `.env` and set:

```env
GROQ_API_KEY=gsk_your_key_here
# Optional, but recommended for stage 3 (lifts GitHub's 60 requests/hour limit)
GITHUB_TOKEN=ghp_your_token_here
```

> ℹ️ The first run downloads the embedding model once; after that it loads from cache.

---

## ▶️ Running it

### Option A: Terminal chat

```bash
python rag_assistant.py             # Stage 1
python rag_langchain_assistant.py   # Stage 2
python rag_mcp_assistant.py         # Stage 3
```

### Option B: Browser UI

1. Open `server.py` and set `ACTIVE_DEMO = 1`, `2`, or `3`.
2. Start the server:
   ```bash
   python server.py
   ```
3. Open `index.html` in your browser. It talks to `http://localhost:8000`.

---

## 🖥 Web interface

- Chat view with suggested questions in a sidebar, tailored to the active stage
- Answers arrive as an event stream, along with log lines showing which sources or tools were used
- CORS is enabled, so the HTML file can be opened straight from disk

---

## 🔌 API reference

Base URL: `http://localhost:8000`

### `GET /info`
Returns the active stage and its suggested prompts.

```json
{ "demo": 2, "label": "Demo 2 — RAG + LangChain ...", "tips": ["..."] }
```

### `POST /chat`
Body: `{ "query": "How do I define a path parameter?" }`
Responds with a Server-Sent Events stream:

| Event | Payload |
|---|---|
| `log` | A line describing sources or tool usage |
| `answer` | The final answer text |
| `done` | End of stream |
| `error` | Error message |

An empty query returns HTTP 400.

---

## 🔧 Configuration

| Setting | Where | Default |
|---|---|---|
| `GROQ_API_KEY` | `.env` | required |
| `GITHUB_TOKEN` | `.env` | optional |
| `GROQ_MODEL` | `.env` (stage 1) | `openai/gpt-oss-20b`, with automatic fallback to `openai/gpt-oss-120b` |
| `ACTIVE_DEMO` | `server.py` | `2` |
| `GITHUB_REPO` | `rag_mcp_assistant.py` | `tiangolo/fastapi` |
| `CHUNK_SIZE` / `CHUNK_OVERLAP` / `TOP_K` | each script | 500 / 50 / 4 |

**Pointing it at a different repository:** change `GITHUB_REPO` in `rag_mcp_assistant.py`, update the document URLs in `load_documents()` in `rag_langchain_assistant.py`, then delete `chroma_db/` so the index rebuilds.

---

## 💬 Example questions

| Try this | Expected behaviour |
|---|---|
| "What are path parameters in FastAPI?" | Answered from indexed docs |
| "Can you show me an example?" | Stage 2+: uses chat memory |
| "What did I first ask you?" | Stage 2+: recalled; stage 1: fails by design |
| "Any open issues about WebSockets?" | Stage 3: calls the issues tool |
| "What features are being worked on right now?" | Stage 3: calls the PR tool |
| "How many stars does FastAPI have?" | Stage 3: calls the stats tool |
| "Compare the docs on routing with open routing issues" | Stage 3: uses several tools |

---

## 🩺 Troubleshooting

| Problem | Fix |
|---|---|
| `faiss-cpu` fails to install | `pip install faiss-cpu --no-cache-dir` |
| First run is slow | Embedding model is downloading (one time) |
| Groq rate limit or model error | Wait a minute, or set `GROQ_MODEL` to another available model |
| GitHub rate-limit errors | Add `GITHUB_TOKEN` to `.env` |
| Chroma won't load | Delete `chroma_db/` and rerun |
| FAISS won't load | Delete `faiss_store/` and rerun |
| `hub.pull` fails in stage 3 | `pip install langchainhub` and check your internet connection |
| UI shows no response | Confirm `python server.py` is running on port 8000 |

---

## 🛣 Roadmap

- [ ] Accept any repository URL from the UI instead of a hard-coded repo
- [ ] Index source code, not just documentation
- [ ] Real token streaming in the chat window
- [ ] Persistent per-user chat history
- [ ] Run the tools through a real MCP server
- [ ] Docker setup for one-command start

---

## 👥 Team

| Name | Role |
|---|---|
| _Your name_ | _e.g. RAG pipeline_ |
| _Teammate_ | _e.g. Frontend_ |
| _Teammate_ | _e.g. Agent & GitHub tools_ |

---

## 📄 License

Add a license of your choice (for example MIT) before publishing.

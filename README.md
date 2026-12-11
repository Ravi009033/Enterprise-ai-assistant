# Unified Enterprise AI Assistant

An enterprise-oriented AI assistant that combines document-grounded
question answering, general-purpose LLM responses, employee HR
workflows, and real-time voice interaction in one application.

The system uses **FastAPI** for the backend and **Streamlit** for the
user interface. It integrates **Gemini**, **LangChain**, **LangGraph**,
**ChromaDB**, **Hugging Face embeddings**, and **Deepgram** speech
services.

> **Project status:** This README describes the implemented project
> features and representative architecture. Review the setup values,
> file paths, and implementation notes against your current repository
> before publishing.

## Features

-   **Intelligent query routing:** Routes incoming requests to document
    RAG, general LLM chat, or HR tools based on the query.
-   **Retrieval-Augmented Generation (RAG):** Ingests PDF documents,
    splits text into chunks, creates embeddings, and retrieves relevant
    context from ChromaDB.
-   **Context-aware chat:** Uses conversation history and session
    identifiers to support follow-up questions.
-   **Real-time voice assistant:** Uses Deepgram Nova-3 for
    speech-to-text and Deepgram Aura for text-to-speech, with audio
    streaming over WebSockets.
-   **Voice interruption handling:** Uses request tracking to avoid
    sending stale AI responses after a newer voice request has arrived.
-   **Employee HR workflows:** Supports employee-oriented operations
    such as checking leave balance and handling HR-related requests.
-   **Authentication and authorization:** Uses JWT-based authentication
    and role-aware access for employee and HR workflows.

## Architecture

``` mermaid
flowchart TD
    U[User] --> UI[Streamlit UI]
    UI --> API[FastAPI Backend]

    API --> AUTH[JWT Authentication]
    API --> ROUTER[Query Router]

    ROUTER --> RAG[RAG Pipeline]
    ROUTER --> LLM[General LLM]
    ROUTER --> HR[HR Tools]

    RAG --> DOC[PDF Ingestion and Chunking]
    DOC --> EMB[Hugging Face Embeddings]
    EMB --> DB[(ChromaDB)]
    DB --> RET[Relevant Context Retrieval]
    RET --> GEM[Gemini LLM]

    LLM --> GEM
    HR --> SQL[(HR Database)]

    UI <-->|WebSocket Audio| VOICE[Voice Service]
    VOICE --> DGSTT[Deepgram Speech-to-Text]
    DGSTT --> API
    API --> DG TTS[Deepgram Text-to-Speech]
    DG TTS --> UI
```

## Technology Stack

  Area                      Technologies
  ------------------------- -------------------------
  Language                  Python 3.11
  Backend                   FastAPI
  Frontend                  Streamlit
  LLM                       Google Gemini
  Orchestration             LangChain, LangGraph
  RAG / Vector store        ChromaDB
  Embeddings                Hugging Face embeddings
  Speech-to-text            Deepgram Nova-3
  Text-to-speech            Deepgram Aura
  Real-time communication   WebSockets
  Authentication            JWT
  Data validation           Pydantic
  Testing                   Pytest

## How It Works

### 1. Intelligent query routing

When a user submits a message, the backend determines which workflow
should handle it:

-   **RAG route:** Questions about uploaded policies or internal
    documents.
-   **General LLM route:** General knowledge, Python, SQL, and other
    technical questions.
-   **Tool route:** Structured HR operations, such as checking an
    employee's leave balance.

This separation helps avoid retrieving documents when a tool or a
general LLM response is more appropriate.

### 2. RAG document question answering

1.  A user uploads a PDF document.
2.  The backend extracts its text.
3.  The text is divided into smaller chunks.
4.  Hugging Face embeddings convert chunks into vector representations.
5.  Chunks and their metadata are stored in ChromaDB.
6.  A user's question is embedded and used to retrieve relevant chunks.
7.  Retrieved context is supplied to Gemini to generate a grounded
    response.

A relevance threshold can be used to avoid answering from unrelated
document content. When relevant context is not found, the application
can return a suitable fallback instead of presenting an unsupported
answer.

### 3. Voice interaction

1.  The browser establishes an authenticated WebSocket connection.
2.  Audio chunks are streamed to the backend.
3.  Deepgram Nova-3 produces live transcription results.
4.  Once a final transcript is available, it is passed to the chat
    workflow.
5.  The generated answer is converted to speech using Deepgram Aura.
6.  The answer and audio are sent back to the frontend.

Request tracking helps prevent an older response from being delivered
after a newer request has superseded it. This is stale-response
protection; it does not by itself forcibly stop work already running in
a background thread.

### 4. HR workflows

Authenticated users can access supported HR operations according to
their role. For example, an employee can ask for their leave balance,
while role-based authorization controls access to HR-specific
operations.

## Representative Project Structure

The structure below is representative. Update it to match the exact
files and folders in your repository.

``` text
enterprise-ai-assistant/
├── backend/
│   └── app/
│       ├── api/
│       │   ├── routes/
│       │   └── websocket.py
│       ├── core/
│       │   └── dependencies.py
│       ├── services/
│       │   ├── chat_service.py
│       │   └── speech_service.py
│       ├── config.py
│       └── main.py
├── frontend/
│   ├── app.py
│   └── api_client.py
├── documents/
├── tests/
├── .env.example
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

-   Python 3.11
-   Google Gemini API key
-   Deepgram API key
-   Git

### 1. Clone the repository

Replace `YOUR_USERNAME` with your GitHub username and update the
repository name if needed.

``` bash
git clone https://github.com/Ravi009033/enterprise-ai-assistant.git
cd enterprise-ai-assistant
```

### 2. Create and activate a virtual environment

**Windows PowerShell**

``` powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux**

``` bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

``` bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the location expected by your application. Add
the keys required by your configuration.

Example:

``` env
GEMINI_API_KEY=your_gemini_api_key
DEEPGRAM_API_KEY=your_deepgram_api_key
SECRET_KEY=replace_with_a_strong_secret
```

Do not commit your real `.env` file or API keys to GitHub. Keep `.env`
in `.gitignore`. If your project uses different variable names, use the
names defined in your configuration module.

### 5. Run the backend

Use the actual import path for your FastAPI application. For example, if
the application object is `app` in `backend/app/main.py`:

``` bash
uvicorn backend.app.main:app --reload
```

### 6. Run the frontend

If your Streamlit entry point is `frontend/app.py`:

``` bash
streamlit run frontend/app.py
```

Open the local URL printed by Streamlit in your browser. The backend URL
and WebSocket URL should match the values configured by your frontend.

## Example Workflows

### Document question answering

Upload a policy PDF and ask a question about its contents. The RAG
pipeline retrieves relevant passages and uses them as context for the
generated answer.

### General technical question

Ask a general question, such as one about Python or SQL. The router can
send it to the general LLM workflow rather than the document retrieval
pipeline.

### Employee leave balance

An authenticated employee can ask for their leave balance. The request
is handled by the HR tool workflow using the authenticated user's
identity and applicable authorization rules.

### Voice conversation

Start a voice session, speak into the microphone, and receive a
transcribed and spoken response through the WebSocket-based voice
workflow.

## Security Considerations

-   Keep API keys and secrets in environment variables.
-   Validate JWTs before accepting protected WebSocket sessions.
-   Apply role-based authorization to sensitive HR operations.
-   Validate incoming request data with Pydantic models.
-   Avoid logging access tokens, passwords, or sensitive employee
    information.
-   Use HTTPS/WSS in production.
-   Configure appropriate timeouts, request limits, and error handling.

## Reliability and Production Hardening

The following are important production considerations. Include them as
implemented features only if they are present in your current codebase:

-   Shared rate limiting with Redis when running multiple backend
    instances.
-   Distributed concurrency limits for external speech-service sessions.
-   Bounded admission queues and timeouts to protect the service during
    traffic spikes.
-   Centralized logging, metrics, tracing, and alerting.
-   Durable queues for suitable background jobs, such as large
    document-ingestion tasks.
-   Database migrations, backups, and connection-pool configuration.
-   Automated tests for authentication, routing, RAG retrieval, HR
    operations, and WebSocket behavior.
-   Containerization and deployment configuration for repeatable
    environments.

## Testing

If your repository includes Pytest tests, run:

``` bash
pytest
```

Add or update tests as the application evolves. In particular, test
invalid or expired JWTs, role restrictions, missing or irrelevant
document context, HR tool errors, and WebSocket disconnect/interruption
behavior.

## Future Enhancements

Potential next steps include:

-   Redis-backed distributed rate limiting and shared session
    coordination.
-   More robust cancellation of in-flight LLM and speech tasks.
-   Background document ingestion with a task queue.
-   Improved observability and performance monitoring.
-   Docker-based deployment and CI/CD automation.
-   Expanded automated test coverage and load testing.

## Author

**Ravi Kumar**

Python Backend \| AI/ML \| Generative AI

------------------------------------------------------------------------


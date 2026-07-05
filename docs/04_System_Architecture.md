# EngineerOS System Architecture (MVP)

## Overview

EngineerOS follows a modular multi-agent architecture where each AI agent is responsible for a specific stage of the software development lifecycle.

The user interacts with the frontend, which communicates with the FastAPI backend. The backend forwards requests to the LangGraph Workflow Orchestrator, which coordinates the specialized AI agents.

---

## High-Level Architecture

```mermaid
flowchart TD

    U[👤 User]

    FE[⚛️ React Frontend]

    API[⚡ FastAPI Backend]

    LG[🧠 LangGraph Workflow Orchestrator]

    RA[📋 Requirement Agent]

    AA[🏗️ Architecture Agent]

    SP[📅 Sprint Planning Agent]

    CA[💻 Coding Agent]

    DB[(PostgreSQL)]

    VDB[(Qdrant Vector DB)]

    LLM[Gemini/OpenAI]

    U --> FE

    FE --> API

    API --> LG

    LG --> RA

    RA --> AA

    AA --> SP

    SP --> CA

    RA --> LLM

    AA --> LLM

    SP --> LLM

    CA --> LLM

    API --> DB

    API --> VDB
```

---

## Request Flow

1. User creates a new software project.

2. Frontend sends the request to FastAPI.

3. FastAPI passes the request to LangGraph.

4. Requirement Agent analyzes the idea.

5. Architecture Agent designs the software.

6. Sprint Planning Agent creates milestones.

7. Coding Agent generates implementation.

8. Results are returned to the frontend.

---

## Components

### Frontend
- React
- TypeScript
- Tailwind CSS

### Backend
- FastAPI
- Python

### AI Engine
- LangGraph
- LangChain
- Gemini API

### Database
- PostgreSQL

### Vector Database
- Qdrant

### Authentication
- JWT

### Deployment
- Docker
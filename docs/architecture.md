# Customer Support AI Agent — Architecture

## System Overview

A multi-agent pipeline that processes customer support inquiries through four specialized LLM agents, coordinated by a root orchestrator. The system exposes a FastAPI REST API and includes a browser-based demo UI.

## Agent Pipeline

```mermaid
graph TD
    A[Customer Inquiry] --> B[Root Orchestrator]
    B --> C[1. Classifier Agent]
    C -->|category| D[2. Research Agent]
    D -->|FAQ matches| E[3. Writer Agent]
    E -->|draft response| F[4. Validator Agent]
    F -->|approved| G[Send Response]
    F -->|revision needed| E
```

### Agent Responsibilities

| Agent | Input | Output | LLM Config |
|-------|-------|--------|-----------|
| **Classifier** | Raw customer question | Category label (account/billing/technical/general) | temp=0.2 |
| **Researcher** | Category + question | Relevant FAQ entries | temp=0.2 + FAQ search tool |
| **Writer** | Category + FAQs + question | Professional response draft | temp=0.2 |
| **Validator** | Draft response + original question | Approved / Revision Needed | temp=0.2 |

## Data Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant API as FastAPI Server
    participant O as Orchestrator
    participant CL as Classifier
    participant R as Researcher
    participant W as Writer
    participant V as Validator
    participant FAQ as faqs.json

    C->>API: POST /api/support/inquiry
    API->>O: process(question, email)
    O->>CL: classify(question)
    CL-->>O: category="account"
    O->>R: research(question, category)
    R->>FAQ: search_faqs(keywords)
    FAQ-->>R: matching entries
    R-->>O: faq_results
    O->>W: write(question, category, faqs)
    W-->>O: draft_response
    O->>V: validate(draft, question)
    alt Approved
        V-->>O: approved
        O-->>API: response
        API-->>C: 200 OK
    else Revision Needed
        V-->>O: revision_needed(feedback)
        O->>W: rewrite(draft, feedback)
        W-->>O: revised_response
        O->>V: validate(revised)
        V-->>O: approved
        O-->>API: response
        API-->>C: 200 OK
    end
```

## Component Details

### `agent.py` — Multi-Agent System

- Defines all four agents with system prompts and tool bindings
- Implements the orchestrator that sequences agent calls
- Handles the validation loop (max 2 retries before accepting)
- Entry point for CLI testing with sample inquiries

### `tools.py` — Custom Tools

- `search_faqs(keywords)`: Keyword-based search through `faqs.json`
- `send_email(to, subject, body)`: Mock email tool (logs to `response_log.txt`)

### `api_server.py` — REST API

- FastAPI application with CORS middleware
- Three endpoints: `/api/support/inquiry` (POST), `/api/support/health` (GET), `/api/support/stats` (GET)
- Stateless request handling — no database required

### `demo/index.html` — Web Interface

- Vanilla HTML/JS single-page interface
- Preset question buttons for quick testing
- Real-time display of processing steps

## Technology Choices

| Decision | Choice | Rationale |
|----------|--------|-----------|
| LLM | Google Gemini 2.5 Flash | Free tier, fast inference, good instruction following |
| API Framework | FastAPI | Async, auto-docs, minimal boilerplate |
| Search | Keyword matching | Simple, deterministic, sufficient for 12 FAQs |
| Frontend | Vanilla JS | No build step, single file, easy to demo |
| Deployment | Cloud Run ready | Dockerfile included, stateless, scales to zero |

## Extending the System

To add a new agent (e.g., Sentiment Analyzer):

1. Define the agent with a system prompt in `agent.py`
2. Add it to the orchestrator pipeline between Classifier and Researcher
3. Pass sentiment data to the Writer for tone adjustment

No changes needed to existing agents — the pipeline is composable.

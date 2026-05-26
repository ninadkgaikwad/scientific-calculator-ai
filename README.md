# Scientific Calculator AI

Scientific Calculator AI is a project-based full-stack scientific calculator application.

The goal of this project is to learn modern application development by building a complete scientific calculator with:

- React + TypeScript + Vite frontend
- FastAPI backend
- Pydantic request and response schemas
- SQLAlchemy ORM
- PostgreSQL database
- Docker Compose orchestration
- Ollama local LLM assistant
- Zustand UI state
- TanStack Query server state
- calculation history
- saved sessions
- expression validation
- safe scientific expression evaluation
- function plotting
- chatbot/tool-calling workflow assistant
- lifecycle-style UI inspired by the iGridSim demo

## Final Application Goal

The final application will allow a user to enter scientific expressions, validate them, evaluate them safely, save calculation history, plot functions, manage sessions, and ask a local LLM assistant for help.

## Week 1 Day 1 Status

Week 1 Day 1 focuses on the full-stack mental model and project architecture.

Created today:

- `README.md`
- `docs/architecture.md`

No heavy implementation is done yet.

## Core Architecture

```text
User action
→ React component
→ Zustand UI state
→ TanStack Query / API client
→ FastAPI route
→ Pydantic request schema
→ service layer
→ SQLAlchemy repository
→ PostgreSQL database
→ response schema
→ frontend UI update
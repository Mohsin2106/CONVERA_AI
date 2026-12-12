# CONVERA AI

### Many Agents. One Intelligence.

An adaptive multi-agent autonomous research platform that coordinates six specialized AI agents to plan, research, analyze, verify, and synthesize evidence-backed research reports.

---

## Overview

CONVERA AI is a full-stack application that simulates and prepares for real multi-agent LLM orchestration. A user enters a research question, and CONVERA's six agents collaborate through a structured workflow:

```
User Research Question
        ↓
Planning Agent
        ↓
Web Research Agent  ‖  Academic Research Agent
        ↓
Analysis Agent
        ↓
Verification Agent
        ↓
Knowledge Gap Detection → Adaptive Replanning (if needed)
        ↓
Synthesis Agent
        ↓
Final Research Report
```

The system supports **adaptive iterations** — when evidence is insufficient, it automatically replans and launches additional research passes.

## Features

- **Multi-agent visualization** — glowing CONVERA core with six orbiting agents connected by animated communication paths
- **0–100% live progress** — driven by structured agent lifecycle events (not a fake timer)
- **Adaptive research loop** — visualizes knowledge gap detection and iteration replanning
- **Evidence verification** — claims are cross-checked; conflicting evidence is surfaced transparently
- **Sources explorer** — search, filter, and sort all gathered sources with relevance/credibility scoring
- **Research history** — browse, reopen, and delete past investigations
- **Structured reports** — executive summaries, key findings, evidence mappings, limitations, knowledge gaps
- **Authentication** — email/password with Supabase Auth, protected routes, per-user data isolation
- **Settings** — profile, password, research defaults, and LLM provider configuration UI
- **Responsive design** — desktop-first with tablet and mobile support
- **Accessibility** — keyboard navigation, ARIA labels, reduced-motion support

## Tech Stack

### Frontend
- React 18 + TypeScript
- Vite 7
- Tailwind CSS 3 (custom design system)
- Framer Motion (animations)
- React Router (routing)
- Lucide React (icons)
- Supabase JS (auth + data)

### Backend (architecture ready)
- Python + FastAPI
- LangGraph (multi-agent workflow)
- SQLAlchemy + Alembic (ORM + migrations)
- Pydantic (validation)
- JWT + Argon2 (auth)
- ChromaDB (vector storage / RAG)
- FastAPI WebSockets (real-time events)
- Pytest (testing)

### Infrastructure
- Docker + Docker Compose
- Supabase (PostgreSQL + Auth + RLS)

## Folder Structure

```
convera-ai/
├── src/                        # Frontend source
│   ├── components/             # Reusable UI components
│   │   ├── agents/             # Multi-agent visualization
│   │   ├── auth/               # Auth layout + protected routes
│   │   ├── brand/              # Logo
│   │   ├── layout/             # App shell (sidebar, topbar)
│   │   └── ui/                 # Glass cards, badges, loaders
│   ├── context/                # Auth context
│   ├── data/                   # Static agent definitions
│   ├── lib/                    # Utilities (supabase client, cn)
│   ├── pages/                  # Route pages
│   │   ├── app/                # Dashboard, research, sources, etc.
│   │   └── auth/               # Login, signup, forgot password
│   ├── services/               # Data services (API + mock)
│   ├── types/                  # Shared TypeScript types
│   └── index.css              # Global styles + Tailwind
├── backend/                    # Python backend
│   ├── app/
│   │   ├── agents/             # LangGraph workflow + agent definitions
│   │   ├── api/                # FastAPI routes (auth, users, research)
│   │   ├── models/             # SQLAlchemy ORM models
│   │   ├── rag/                # Document ingestion + vector retrieval
│   │   ├── schemas/            # Pydantic request/response schemas
│   │   ├── security/           # Auth, validation, prompt injection
│   │   ├── services/           # LLM + search service layers
│   │   ├── websocket/          # WebSocket connection manager
│   │   ├── config.py           # Environment-driven settings
│   │   ├── database.py         # SQLAlchemy engine + session
│   │   └── main.py             # FastAPI app entry point
│   ├── alembic/                # Database migrations
│   ├── tests/                  # Pytest tests
│   ├── requirements.txt
│   └── .env.example
├── supabase/                   # Applied database migrations
├── public/                     # Static assets
├── Dockerfile
├── docker-compose.yml
├── SECURITY.md
└── README.md
```

## Frontend Setup

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Type check
npm run typecheck
```

The frontend connects to Supabase automatically — environment variables are pre-configured.

## Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your database URL, JWT secret, and LLM API keys

# Run database migrations
alembic upgrade head

# Start the server
uvicorn app.main:app --reload --port 8000
```

## Database Setup

The application uses Supabase (PostgreSQL) with Row Level Security. Tables are already created via migrations:

- `research_projects` — user-owned research investigations
- `sources` — gathered sources per project
- `claims` — extracted claims with verification status
- `agent_activities` — real-time agent event log
- `research_iterations` — adaptive research iteration tracking
- `reports` — generated research reports (JSONB findings/gaps)
- `uploaded_documents` — RAG document metadata
- `audit_logs` — security audit trail

All tables have RLS enabled with ownership-scoped policies. Users can only access their own data.

## Environment Variables

### Frontend (`.env`)
```
VITE_SUPABASE_URL=          # From your Supabase project settings
VITE_SUPABASE_ANON_KEY=     # From your Supabase project settings
VITE_API_URL=http://localhost:8000
```

### Backend (`backend/.env`)
See `backend/.env.example` for the full list. Key variables:
```
DATABASE_URL=               # PostgreSQL connection string
JWT_SECRET=                 # Random secret for JWT signing
OPENAI_API_KEY=             # For LLM agent execution
LLM_PROVIDER=openai         # openai | anthropic | google
VECTOR_DB_PATH=             # ChromaDB storage path
CORS_ORIGINS=               # Allowed frontend origins
```

## API Documentation

Once the backend is running, visit `http://localhost:8000/docs` for interactive API documentation (Swagger UI).

### Key Endpoints
| Method | Path | Description |
|--------|------|-------------|
| POST | `/auth/register` | Create account |
| POST | `/auth/login` | Sign in |
| POST | `/auth/refresh` | Refresh access token |
| GET | `/users/me` | Get profile |
| POST | `/research` | Create research project |
| GET | `/research` | List projects |
| GET | `/research/{id}` | Get project details |
| POST | `/research/{id}/start` | Start agent execution |
| GET | `/research/{id}/status` | Get current status |
| GET | `/research/{id}/sources` | Get sources |
| GET | `/research/{id}/report` | Get generated report |
| DELETE | `/research/{id}` | Delete project |
| WS | `/ws/research/{id}` | Real-time agent events |

## Testing

### Frontend
```bash
npm run build     # Type checking + build verification
```

### Backend
```bash
cd backend
pytest
```

## Docker

```bash
# Build and run all services
docker-compose up --build

# Frontend: http://localhost:5173
# Backend:  http://localhost:8000
# DB:       localhost:5432
```

## Security

See [SECURITY.md](SECURITY.md) for the full security documentation covering authentication, RLS, input validation, prompt injection prevention, secrets management, and agent safety boundaries.

## Mock vs. Real Functionality

CONVERA AI is designed with clear separation between UI and real AI:

- **Frontend UI** — fully functional and production-quality
- **Database + Auth** — real Supabase with RLS (live)
- **Research API** — real CRUD operations via Supabase (live)
- **Agent workflow** — mock event service drives the UI; real LangGraph workflow is architecturally ready in `backend/app/agents/`
- **LLM calls** — integration points defined in `backend/app/services/llm_service.py`; activate by setting API keys in `.env`
- **RAG** — ingestion and retrieval pipelines defined in `backend/app/rag/`; activate by running the backend with ChromaDB

This allows the project to be developed and demoed end-to-end, then connected to real AI by setting environment variables — no code changes needed.

## Future Improvements

- Connect real LangGraph workflow to WebSocket event streaming
- Add real web search integration (Serper/SerpAPI)
- Add academic search (Semantic Scholar API)
- Implement PDF/DOCX export for reports
- Add real-time collaboration on research projects
- Add cost tracking and budget limits per user
- Add admin dashboard for system monitoring

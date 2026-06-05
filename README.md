# Mediko Knowledge — Healthcare Drug Intelligence Platform

Mediko Knowledge is a stateless, high-performance web platform for drug intelligence, FDA alerts tracking, adverse-reaction visualization, and drug interaction mapping.

## Tech Stack
- **Backend**: FastAPI, SQLAlchemy (asyncpg), PostgreSQL, Redis caching, structlog.
- **Frontend**: React (TypeScript), Vite, TanStack Query, Recharts, Tailwind CSS.

## Getting Started

### Backend Setup
1. Move to backend: `cd backend`
2. Install dependencies: `pip install -r requirements.txt`
3. Configure environment: Copy `.env.example` to `.env` and fill values
4. Run migrations/seed database: `python -m app.etl.seed`
5. Start server: `uvicorn main:app --reload`

### Frontend Setup
1. Move to frontend: `cd frontend`
2. Install dependencies: `npm install`
3. Start development server: `npm run dev`

# Agent Memory OS

A persistent memory layer for AI agents. Capture, store, and semantically search every decision your agents make — so they learn from the past instead of starting from zero.

## Architecture

```
agent-memory-os/
├── backend/          # FastAPI + Supabase + Qdrant
├── sdk/              # Python SDK (pip install agentmemory)
└── frontend/         # React dashboard
```

## Stack

| Layer | Technology |
|-------|-----------|
| Backend API | FastAPI (Python) |
| Relational DB | Supabase (PostgreSQL) |
| Vector DB | Qdrant |
| Embeddings | OpenAI text-embedding-3-small |
| Frontend | React + Vite |

---

## Quick start

### 1. Clone & configure

```bash
git clone https://github.com/yourname/agent-memory-os
cd agent-memory-os
```

### 2. Backend

```bash
cd backend
cp .env.example .env        # Fill in your keys
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**.env values needed:**
```
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_KEY=your-service-role-key
QDRANT_URL=http://localhost:6333
OPENAI_API_KEY=sk-...
```

### 3. Qdrant (local)

```bash
docker run -p 6333:6333 qdrant/qdrant
```

### 4. Supabase schema

Run `backend/schema.sql` in your Supabase SQL editor.

### 5. Frontend

```bash
cd frontend
npm install
npm run dev
```

### 6. SDK

```bash
pip install -e ./sdk
```

---

## SDK usage

```python
from agentmemory import MemoryOS, remember

# Initialize
memory = MemoryOS(api_key="mem_sk_...", agent_id="pricing-agent")

# Option 1: decorator (zero boilerplate)
@remember(memory, tags=["pricing"])
def decide_discount(customer: dict, order: dict) -> dict:
    # your agent logic
    return {"decision": "approve", "discount": 0.15}

# Option 2: context manager (captures timing automatically)
with memory.capture(input={"task": "approve discount?"}) as ctx:
    result = run_agent(task)
    ctx.output = result
    ctx.outcome = "success"

# Option 3: manual
mem = memory.store(
    input={"task": "should we approve this?"},
    output={"decision": "yes", "reasoning": "..."},
    outcome="success",
    latency_ms=1240,
)

# Search past decisions semantically
results = memory.search("discount approval enterprise customer", top_k=5)
for r in results.memories:
    print(f"{r.relevance_score:.0%} — {r.output}")
```

## API endpoints

| Method | Path | Description |
|--------|------|-------------|
| POST | `/api/v1/memories/` | Store a memory |
| GET | `/api/v1/memories/` | List memories |
| GET | `/api/v1/memories/{id}` | Get one memory |
| PATCH | `/api/v1/memories/{id}/outcome` | Update outcome |
| DELETE | `/api/v1/memories/{id}` | Delete memory |
| POST | `/api/v1/search/` | Semantic search |
| GET | `/api/v1/agents/` | List agents |
| POST | `/api/v1/agents/` | Register agent |
| GET | `/api/v1/analytics/summary` | Analytics |

All requests require `X-Api-Key` header.

## Roadmap

- [ ] Cross-agent memory sharing with permission controls
- [ ] Automatic PII redaction before storage
- [ ] Memory expiry policies
- [ ] LangChain / CrewAI native integrations
- [ ] Self-hosted deployment (Docker Compose)
- [ ] Memory analytics and pattern detection

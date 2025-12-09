# Personalized HackerNews

A personalized, intelligent HackerNews feed powered by semantic search, LLM-driven memory compilation, and graph-based recommendations.

## Overview

This project builds a next-generation HackerNews reader that learns your preferences and delivers a personalized experience through:

- **Semantic Search**: Find stories and comments by meaning, not just keywords
- **Topic Clustering**: Automatically organize content into coherent themes
- **Compiled Memories**: Natural language preferences that compile into feed adjustments
- **Graph-Based Recommendations**: Neo4j-powered user-topic-story relationships
- **Personalized Summaries**: Context-aware summaries tailored to your interests
- **Token-Aware Context**: Smart truncation that respects LLM context windows

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   FastAPI   │────▶│  PostgreSQL  │     │   Neo4j     │
│   Backend   │     │   (Stories,  │     │   (Graph)   │
│             │     │   Comments,  │     │             │
│             │     │   Memories)  │     │             │
└──────┬──────┘     └──────────────┘     └─────────────┘
       │
       │
       ▼
┌─────────────┐     ┌──────────────┐
│   Chroma/   │     │  HN API      │
│  pgvector   │────▶│  Integration │
│  (Embeddings)│     │             │
└─────────────┘     └──────────────┘
```

## Development Plan

**Total time:** 30 hours across 15 sessions × 2 hours each

### Week 1: Foundations + First Eval (10 hours)

- [ ] **Session 1**: Project Skeleton + Docker Baseline [#1](../../issues/1)
- [ ] **Session 2**: Test Dataset & DB Ingestion [#2](../../issues/2)
- [ ] **Session 3**: Stories & Comments API [#3](../../issues/3)
- [ ] **Session 4**: Token Budgeting & Context Management [#4](../../issues/4)
- [ ] **Session 5**: Vector DB + Semantic Search + Eval Harness v0 [#5](../../issues/5)
- [ ] **Session 6**: Neo4j Graph Model (User–Topic–Story) [#6](../../issues/6)

### Week 2: Semantics, Clustering, Scoring, HN API, Memory Model (10 hours)

- [ ] **Session 7**: Semantic Comment Search + Context Windows [#7](../../issues/7)
- [ ] **Session 8**: Topic Clustering (k-means / HDBSCAN) + Eval v1 [#8](../../issues/8)
- [ ] **Session 9**: Scoring Module (Story / Discussion / You) + Eval v1.5 [#9](../../issues/9)
- [ ] **Session 10**: Real HN API Integration + Live Data Mode [#10](../../issues/10)
- [ ] **Session 11**: Memory Data Model & LLM Compilation v1 [#11](../../issues/11)

### Week 3: Memory Tree, Personal Summaries, Debugging & Final Eval (10 hours)

- [ ] **Session 12**: Compiled Memory Tree View Model [#12](../../issues/12)
- [ ] **Session 13**: Personalized "Summary For You" + Eval v3 [#13](../../issues/13)
- [ ] **Session 14**: Debugging Indexing Failures & Robustness [#14](../../issues/14)
- [ ] **Session 15**: End-to-End Demo & Final Eval Pass [#15](../../issues/15)

## Quick Start

### Prerequisites

- Docker & Docker Compose
- Python 3.11+
- OpenAI API key (or other LLM provider)

### Setup

```bash
# Clone the repository
git clone https://github.com/dramdass/hackernews-for-you.git
cd hackernews-for-you

# Start all services
docker compose up -d

# Ingest test data
python scripts/ingest_test_data.py

# Index vectors
python scripts/index_stories_vectors.py
python scripts/index_comments_vectors.py

# Seed graph
python scripts/seed_topics_graph.py

# Verify health
curl http://localhost:8000/health
```

### Running Evals

```bash
# Search evaluation
python evals/run_search_eval.py

# Personalized ranking evaluation
python evals/run_personalized_eval.py

# Full evaluation suite
python evals/run_full_eval.py
```

### End-to-End Demo

```bash
# Run complete demo pipeline
python scripts/demo_end_to_end.py
```

## Project Structure

```
hackernews-for-you/
├── backend/              # FastAPI application
│   ├── main.py          # API routes
│   ├── models.py        # Data models
│   ├── scoring.py       # Recommendation scoring
│   └── token_utils.py   # Token budgeting
├── frontend/            # UI (stub for now)
├── infra/               # Infrastructure configs
│   └── docker-compose.yml
├── data/                # Test datasets
│   ├── stories.json
│   └── comments.json
├── scripts/             # Data ingestion & indexing
│   ├── ingest_test_data.py
│   ├── ingest_live_hn_batch.py
│   ├── index_stories_vectors.py
│   ├── index_comments_vectors.py
│   ├── cluster_topics.py
│   ├── seed_topics_graph.py
│   └── demo_end_to_end.py
├── evals/               # Evaluation harness
│   ├── search_eval_v0.json
│   ├── run_search_eval.py
│   ├── run_personalized_eval.py
│   ├── run_indexing_diagnostics.py
│   └── run_full_eval.py
└── README.md
```

## Key Features

### Semantic Search
Query by meaning across stories and comments using vector embeddings.

```bash
curl "http://localhost:8000/search?q=postgres+locking"
curl "http://localhost:8000/search/comments?q=distributed+systems+gotchas"
```

### Personalized Feed
Three-component scoring system:
- **Story Score**: Time decay + HN score + topic relevance
- **Discussion Score**: Comment depth + volume + quality
- **You Score**: Alignment with your compiled preferences

```bash
curl "http://localhost:8000/stories/personalized"
```

### Compiled Memories
Add preferences in natural language, get structured feed effects:

```bash
curl -X POST "http://localhost:8000/memories" \
  -H "Content-Type: application/json" \
  -d '{"text": "More low-level OS internals, less AI hype"}'

curl "http://localhost:8000/user/model/tree"
# Returns:
# {
#   "memory_text": "More low-level OS internals, less AI hype",
#   "parsed_concepts": {
#     "topics": [{"name": "OS Kernels", "weight_delta": 0.8}],
#     "preferences": [{"key": "technical_depth", "weight_delta": 0.6}]
#   },
#   "feed_effects": ["Boosts OS Kernels", "Downranks AI Research"]
# }
```

### Graph-Based Recommendations
Neo4j tracks relationships between users, topics, and stories for collaborative filtering.

```bash
curl "http://localhost:8000/graph/recommendations"
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check |
| `/stories` | GET | List stories with pagination |
| `/stories/{id}` | GET | Get single story |
| `/stories/{id}/comments` | GET | Get story comments |
| `/stories/{id}/summary` | POST | Global summary |
| `/stories/{id}/summary_for_you` | POST | Personalized summary |
| `/stories/personalized` | GET | Personalized feed |
| `/search` | GET | Semantic story search |
| `/search/comments` | GET | Semantic comment search |
| `/topics` | GET | List topic clusters |
| `/memories` | POST | Add user memory |
| `/memories/compiled` | GET | Get compiled memories |
| `/user/model/tree` | GET | Memory tree view |
| `/graph/recommendations` | GET | Graph-based recommendations |

## Development

### Adding a New Endpoint

1. Define route in `backend/main.py`
2. Add data models in `backend/models.py`
3. Write tests in `backend/tests/`
4. Update eval harness if needed

### Running Tests

```bash
docker compose exec backend pytest
```

### Database Migrations

```bash
# Create migration
docker compose exec backend alembic revision --autogenerate -m "description"

# Apply migration
docker compose exec backend alembic upgrade head
```

## Evaluation Framework

The project includes a comprehensive eval harness:

- **Search Eval**: Precision@k for semantic search
- **Personalized Eval**: Topic relevance in personalized rankings
- **Memory Eval**: Concept extraction accuracy
- **Indexing Diagnostics**: Pipeline health monitoring

All evals output machine-readable metrics for tracking progress.

## Contributing

This is a learning project following a structured 15-session curriculum. Each session has:
- Clear learning objectives
- Concrete tasks with acceptance criteria
- Demo requirements
- Eval extensions

See the [Development Plan](#development-plan) section and linked issues for details.

## License

MIT

## Resources

- [HackerNews API](https://github.com/HackerNews/API)
- [Chroma Vector DB](https://www.trychroma.com/)
- [Neo4j Graph Database](https://neo4j.com/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)

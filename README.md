# CampusLENS AI

Smart Campus. Smarter Recovery. Multimodal AI Lost & Found for SGT University.

## Quick start (Phase 1)
```bash
cp .env.example .env        # then edit values
docker compose up -d --build
docker compose exec db psql -U campuslens -d campuslens -c "CREATE EXTENSION IF NOT EXISTS vector;"
curl http://localhost:8000/health
docker compose exec backend pytest -v
```

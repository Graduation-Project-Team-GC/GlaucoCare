# GlaucoCare

AI-Driven Multimodal Platform for Glaucoma Screening, Clinical Decision Support,
and Vision Preservation — fusing Color Fundus Photography (CFP) with Optical
Coherence Tomography (OCT).

This repository is an **empty project skeleton** generated from the
GlaucoCare Implementation Plan (v1.0, December 2026). Every folder below maps
to one of the plan's 12 work tracks and currently contains only a `.gitkeep`
placeholder so the structure can be committed and pushed to GitHub before any
real code is written.

## Repository Structure

```
.
├── frontend/              # Track 1 — Web Frontend (React + TS + Vite)
│   └── src/{pages,components,services,store,assets}
├── mobile/                # Track 2 — Mobile App (Flutter)
│   └── lib/{screens,widgets,services,models}
├── backend/               # Track 3 — Backend API (FastAPI)
│   ├── app/{api,core,models,schemas,services,db}
│   ├── alembic/versions   # DB migrations
│   └── tests
├── database/              # Track 4 — Database & Storage
│   ├── erd                # Entity-Relationship Diagrams
│   ├── migrations
│   └── seed
├── ai-services/           # Tracks 5–9 — AI/DL, Fusion/XAI, RAG, Agents
│   ├── fundus-service/{src,models,notebooks}      # Track 5
│   ├── oct-service/{src,models,notebooks}         # Track 6
│   ├── fusion-xai-service/{src,models}            # Track 7
│   ├── segmentation-service/{src,models}          # Track 7
│   ├── rag-service/{src,ingestion,vectorstore}    # Track 8
│   └── agent-orchestrator/src/{agents,workflows}  # Track 9
├── infra/                 # Track 10 — Security & Networking
│   ├── docker
│   ├── kubernetes
│   ├── nginx
│   ├── vault
│   ├── ci-cd/.github/workflows
│   └── monitoring/{prometheus,grafana}
├── mlops/                 # Track 11 — MLOps / DevOps
│   ├── mlflow
│   └── dvc
├── data/                  # Datasets (never commit real patient data)
│   ├── raw/{fundus,oct}
│   ├── processed
│   └── external-validation
├── tests/                 # Testing & Quality Strategy
│   ├── unit
│   ├── e2e
│   ├── load
│   ├── security
│   └── data-quality
├── docs/                  # Track 12 — UI/UX + general documentation
│   ├── design
│   ├── api-contracts
│   ├── research
│   ├── figma-exports
│   └── reports
└── .github/workflows      # Repo-root CI/CD (GitHub Actions)
```

## Non-Negotiable Engineering Principles

See the full Implementation Plan for details. In short:

- Never fabricate datasets, results, metrics, or citations.
- Never assume Fundus and OCT scans belong to the same patient without
  verifying metadata.
- Patient-level splitting is mandatory — never leak patients across
  train/test.
- Never use the external validation set for tuning.
- Model outputs are decision support only — never a final diagnosis.
- Agents never take a clinically consequential action without explicit
  human approval.
- Security and privacy are design principles, not an afterthought.

## Status

🚧 Skeleton only — no code yet. Follow the Phased Implementation Roadmap
(Section 13 of the plan) starting with Phase 0 (Research & Feasibility) and
Phase 1 (System Design).

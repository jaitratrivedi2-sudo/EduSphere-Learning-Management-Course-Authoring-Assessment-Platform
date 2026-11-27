# EduSphere – Learning Management, Course Authoring & Assessment Platform

[![CI/CD Pipeline](https://github.com/edusphere/edusphere/actions/workflows/ci.yml/badge.svg)](https://github.com/edusphere/edusphere/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Node.js Version](https://img.shields.io/badge/Node.js-v20%2B-green.svg)](https://nodejs.org/)
[![Python Version](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://python.org/)
[![Weaviate Cloud](https://img.shields.io/badge/Database-Weaviate%20Cloud-red.svg)](https://weaviate.io/)

EduSphere is an enterprise-grade Learning Management, Course Authoring, and Assessment platform engineered with Next.js 14 App Router, an Express.js API Gateway, a high-performance Python FastAPI grading and analytics microservice, Redis caching, and Weaviate Cloud as its primary vector and document database.

---

## 1. Project Overview
EduSphere addresses the performance, discovery, and evaluation bottlenecks present in traditional monolith LMS systems. By decoupling course presentation, API orchestration, and numerical grading evaluations, EduSphere provides sub-millisecond deterministic grading, AI-native semantic and hybrid vector search across curriculum materials, server-side sequential lesson unlocking, and cryptographic graduation certificates.

## 2. Project Objectives
- **Zero-Drift Grading**: Offload complex MCQ evaluation, rubric weight normalizations, and CSV batch processing to a dedicated Python microservice.
- **Strict Role-Based Access Control (RBAC)**: Enforce security across 5 distinct system roles (*Learner*, *Instructor*, *Course Author*, *Assessor*, *Administrator*).
- **Semantic & Hybrid Discovery**: Leverage Weaviate Cloud vector embeddings and BM25 search for smart course and content discovery.
- **Tamper-Proof Certificates**: Eliminate unauthorized certificate issuance via mandatory 100% curriculum completion barriers and cryptographic SHA-256 digital signatures.
- **Production DevOps**: Containerize all microservices with Docker Compose and GitHub Actions automated testing pipelines.

---

## 3. Key Features
- **Learner Portal**: Course catalog with real-time hybrid search, enrollment management, curriculum progress trackers, and certificate downloads.
- **Sequential Lesson Player**: Video streaming units with signed playback tokens, article units, attachment downloads, and locked predecessor checks.
- **Deterministic Assessment Engine**: Interactive MCQ exam player with attempt limit validation, deadline enforcement, and instant scoring breakdown.
- **Instructor Course Builder**: Hierarchical course authoring interface for modules, lessons, and assessment questions.
- **Learning Analytics & Early Warning**: Cohort score distributions (Mean, Median, Standard Deviation) and transparent rule-based at-risk learner detection.
- **Public Certificate Verification**: Instant verification of graduate certificates via SHA-256 cryptographic signatures.

---

## 4. Technology Stack

| Layer | Technologies |
|---|---|
| **Frontend** | React.js, Next.js 14 (App Router), TypeScript, Tailwind CSS, Lucide Icons |
| **Core API Gateway** | Node.js, Express.js, TypeScript, JWT, RBAC Middleware, Swagger UI |
| **Microservice** | Python 3.13, FastAPI, Pydantic, NumPy, Pandas, Pytest, HTTPX, ReportLab |
| **Database** | Weaviate Cloud (Native Vector Engine & Unified Store), Redis 7 Cache |
| **DevOps & Testing** | Docker, Docker Compose, GitHub Actions, Jest, Supertest, Pytest |

---

## 5. Architecture Overview

```
[Web Browser / Mobile Client]
              |
              v (HTTPS / REST)
+-------------------------------------------------------------+
|                     Next.js 14 Frontend                    |
|   - Catalog with Hybrid Search   - Sequential Lesson Player |
|   - Assessment Interface         - Analytics Reporting      |
+-------------------------------------------------------------+
              |
              v (REST API v1)
+-------------------------------------------------------------+
|                 Express.js Core API Gateway                 |
|   - JWT Authentication & RBAC    - Sequential Unlocking     |
|   - Resource Ownership Guards    - Certificate Generation   |
+-------------------------------------------------------------+
       |                                   |
       v (HTTP RPC)                        v (REST v1 / Vector)
+-------------------------------+  +---------------------------------+
|   Python 3 FastAPI Service    |  |         Weaviate Cloud          |
|  - Deterministic MCQ Grading  |  |  - Unified Polymorphic Store    |
|  - Rubric Weight Aggregation  |  |  - BM25 & Hybrid Vector Search  |
|  - At-Risk Early Warning      |  |  - Metadata Filtering           |
+-------------------------------+  +---------------------------------+
```

---

## 6. Project Folder Structure

```
edusphere/
├── .github/
│   └── workflows/
│       └── ci.yml               # GitHub Actions CI/CD pipeline
├── analytics-service/           # Python 3 FastAPI microservice
│   ├── app/
│   │   ├── routers/             # grading.py & analytics.py
│   │   └── main.py              # FastAPI application entrypoint
│   ├── tests/                   # Pytest suite
│   ├── Dockerfile
│   └── requirements.txt
├── backend/                     # Node.js Express.js API Gateway
│   ├── src/
│   │   ├── config/              # env.ts
│   │   ├── integrations/        # Video, storage, payment, email mocks
│   │   ├── middleware/          # auth.ts & rbac.ts
│   │   ├── routes/              # Modular REST controllers
│   │   ├── services/            # WeaviateService & State Engines
│   │   ├── app.ts
│   │   └── server.ts
│   ├── tests/                   # Jest integration & security tests
│   ├── Dockerfile
│   └── package.json
├── database/                    # Weaviate Cloud schemas & seeding
│   ├── initialization/          # init_weaviate.py & seed_data.py
│   └── weaviate/                # connection.py, schemas.py, test_search.py
├── docs/                        # Architecture, specs & documentation
│   ├── deployment/              # Production deployment guide
│   ├── incident-simulations/    # RCA incident reports & regression tests
│   ├── openapi.yaml             # OpenAPI 3.0 / Swagger specification
│   └── postman_collection.json  # Postman test collection
├── frontend/                    # Next.js 14 App Router portal
│   ├── src/
│   │   ├── app/                 # Pages (catalog, player, quizzes, admin)
│   │   ├── components/          # Navbar & UI components
│   │   └── lib/                 # api.ts client
│   ├── Dockerfile
│   └── package.json
├── scripts/
│   └── generate_report.py       # ReportLab PDF report generator
├── .env.example                 # Placeholder environment configuration
├── .gitignore
├── docker-compose.yml           # Production multi-service container setup
├── EduSphere_Project_Report.pdf # 6-page comprehensive technical report
└── README.md
```

---

## 7. Installation Instructions

### Prerequisites
- Node.js v20.x or higher
- Python 3.11 or higher
- Git 2.40+
- Docker & Docker Compose (optional for containerized deployment)

### 8. Python Virtual Environment Setup

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**Linux / macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 9. Node.js Installation
Install dependencies for both backend and frontend:
```bash
# Core Express Backend
cd backend
npm install
cd ..

# Next.js Frontend
cd frontend
npm install
cd ..
```

---

## 10. Weaviate Database Configuration

EduSphere connects to Weaviate Cloud via HTTPS.

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Configure credentials in `.env`:
   ```env
   WEAVIATE_URL=your-weaviate-cluster-url.weaviate.cloud
   WEAVIATE_API_KEY=your-weaviate-api-key
   JWT_SECRET=replace_with_strong_random_secret_min_32_chars
   PORT=5000
   FASTAPI_PORT=8000
   ```
> **Security Rule**: Never commit `.env` or write real API keys to repository files.

### 11. Database Initialization & Seeding
Initialize the Weaviate Cloud schema and seed test accounts across all 5 roles:
```bash
# Windows
.\venv\Scripts\python.exe -m database.initialization.init_weaviate
.\venv\Scripts\python.exe -m database.initialization.seed_data

# Linux/macOS
python -m database.initialization.init_weaviate
python -m database.initialization.seed_data
```

### Seed Accounts Created:
- **Learner**: `learner@edusphere.io` / `LearnerPass123!`
- **Instructor**: `instructor@edusphere.io` / `InstructorPass123!`
- **Course Author**: `author@edusphere.io` / `AuthorPass123!`
- **Assessor**: `assessor@edusphere.io` / `AssessorPass123!`
- **Administrator**: `admin@edusphere.io` / `AdminPass123!`

---

## 12. Running the Platform Locally

### Terminal 1: Python FastAPI Microservice
```bash
cd analytics-service
..\venv\Scripts\uvicorn.exe app.main:app --port 8000 --reload
```
API Documentation: [http://localhost:8000/docs](http://localhost:8000/docs)

### Terminal 2: Express.js Core Backend
```bash
cd backend
npm run dev
```
Swagger UI: [http://localhost:5000/api/docs](http://localhost:5000/api/docs)

### Terminal 3: Next.js Frontend Portal
```bash
cd frontend
npm run dev
```
Frontend Web Portal: [http://localhost:3000](http://localhost:3000)

---

## 13. Docker Container Execution
To run the entire multi-service stack with a single command:
```bash
docker-compose up --build
```
This boots:
- Redis (`6379`)
- Python Analytics Service (`8000`)
- Express Backend (`5000`)
- Next.js Web Portal (`3000`)

---

## 14. Testing Instructions

### Run Python Pytest Suite (Grading & Analytics)
```bash
cd analytics-service
..\venv\Scripts\python.exe -m pytest -v
```

### Run Express Jest Suite (RBAC, Workflow & Incidents)
```bash
cd backend
npm test
```

### Run Weaviate Cloud Search Verification
```bash
.\venv\Scripts\python.exe -m database.weaviate.test_search
```

---

## 15. API Documentation
- **Swagger / OpenAPI 3.0**: Available at `http://localhost:5000/api/docs` and committed at [`docs/openapi.yaml`](docs/openapi.yaml).
- **Postman Collection**: Importable collection committed at [`docs/postman_collection.json`](docs/postman_collection.json).

---

## 16. Known Limitations & Architectural Notes
- **Weaviate Cloud Sandbox Quota**: Weaviate Cloud free sandbox tiers enforce a strict quota limit of **1 collection per instance**. Attempting to create multiple collections triggers HTTP 429. EduSphere resolves this with the **Unified Polymorphic Entity Store Pattern**, routing domain entities through a single `EduSphereEntity` collection while preserving complete vector and metadata indexing.
- **Eventual Consistency vs. ACID**: Weaviate operations are atomic per object rather than multi-table ACID transactions. Concurrency protections and referential integrity are managed at the application engine layer.

---

## 17. Future Enhancements
- WebRTC AI Proctoring Integration
- LTI 1.3 Advantage Protocol compliance
- Vectorized personalized remedial learning pathways
- Distributed Multi-Region CDN streaming nodes

---

## 18. License
This project is licensed under the MIT License - see the LICENSE file for details.

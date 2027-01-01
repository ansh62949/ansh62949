![Ansh Pathak, AI and Backend Engineer: local AI systems, agent workflows and distributed backends](profile-banner.svg)

[**Portfolio**](https://portfolio-zhir.vercel.app/) &nbsp;·&nbsp; [**LinkedIn**](https://www.linkedin.com/in/anshpathak/) &nbsp;·&nbsp; [**LeetCode**](https://leetcode.com/u/ansh62949/) &nbsp;·&nbsp; [**Email**](mailto:ansh62949@gmail.com)

## About me

I am a final-year Computer Science (Artificial Intelligence) student at GL Bajaj Institute of Technology and Management, graduating in 2027.

I build LLM applications and backend services with Python, FastAPI, Java and Spring Boot. My interests are local LLM inference, RAG, agent workflows, distributed systems and model fine-tuning.

I am open to AI Engineer, Backend Engineer and Software Engineer roles.

## Featured projects

| Project | Focus | Core stack |
| :--- | :--- | :--- |
| [HerRide](#01--herride) | Ride-hailing backend | Spring Boot, Redis GEO, Kafka |
| [SafeShare AI](#02--safeshare-ai) | Local data protection | LangGraph, Ollama, FastAPI |
| [PRSense AI](#03--prsense-ai) | Pull-request review | LangGraph, pgvector |
| [FlowInbox AI](#04--flowinbox-ai) | Email workflows | LangGraph, hybrid RAG, MCP |

---

### 01 — HerRide

**A women-focused ride-hailing MVP with rider, driver and admin interfaces.**

**Problem:** matching women riders with verified women drivers, with safety workflows around each trip.

![Java 21](https://img.shields.io/badge/Java_21-17181B?style=flat-square&logo=openjdk&logoColor=FFB000) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-17181B?style=flat-square&logo=springboot&logoColor=FFB000) ![Redis GEO](https://img.shields.io/badge/Redis_GEO-17181B?style=flat-square&logo=redis&logoColor=FFB000) ![Kafka](https://img.shields.io/badge/Kafka-17181B?style=flat-square&logo=apachekafka&logoColor=FFB000) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17181B?style=flat-square&logo=postgresql&logoColor=FFB000) ![React](https://img.shields.io/badge/React-17181B?style=flat-square&logo=react&logoColor=FFB000)

- **Driver discovery:** Redis GEO search over `drivers:geo`; trip matching looks within 10 km.
- **Weighted matching:** verified, online women drivers are scored on distance (40%), rating (30%), acceptance rate (20%) and idle time (10%).
- **Trip lifecycle:** Kafka events cover request, acceptance, status, completion and cancellation, with local Spring events as a fallback.
- **Authentication:** stateless JWT security for REST APIs with refresh-token rotation.
- **Safety:** SOS alerts, trusted contacts and ride sharing.

```mermaid
flowchart TB
    subgraph clients["React clients"]
        rider["Rider"]
        driver["Driver"]
        admin["Admin"]
    end
    subgraph backend["Spring Boot"]
        security["Spring Security<br/>JWT"]
        trips["Trip and matching services"]
        sos["SOS workflows"]
        stomp["STOMP broker"]
    end
    redis[("Redis GEO")]
    db[("PostgreSQL")]
    kafka[["Kafka"]]

    rider --> security
    driver --> security
    admin --> security
    security --> trips
    security --> sos
    trips --> redis
    trips --> db
    trips <--> kafka
    sos --> db
    sos --> kafka
    stomp -.-> clients
```

**Limitations:** the frontend demo uses simulated coordinates around Delhi, not live GPS. WebSocket paths are not JWT-protected in the way the REST API is.

[Repository](https://github.com/ansh62949/Herride) · [Live demo](https://herride-six.vercel.app/) · [API docs](https://herride.onrender.com/swagger-ui.html)

---

### 02 — SafeShare AI

**A local-first AI assistant that detects sensitive information in authorized folders, applies sharing policies and creates verified sharing copies.**

**Problem:** sharing project folders, spreadsheets, invoices, resumes and source code externally risks leaking credentials, personal identifiers and financial data.

![FastAPI](https://img.shields.io/badge/FastAPI-17181B?style=flat-square&logo=fastapi&logoColor=FFB000) ![LangGraph](https://img.shields.io/badge/LangGraph-17181B?style=flat-square) ![Ollama](https://img.shields.io/badge/Ollama-17181B?style=flat-square&logo=ollama&logoColor=FFB000) ![Presidio](https://img.shields.io/badge/Presidio-17181B?style=flat-square) ![React](https://img.shields.io/badge/React-17181B?style=flat-square&logo=react&logoColor=FFB000) ![Docker](https://img.shields.io/badge/Docker-17181B?style=flat-square&logo=docker&logoColor=FFB000)

- **Smart intent routing:** recognized commands run deterministically in 191.0 ms avg on a 7-command synthetic suite (~98.4% lower avg latency than forced local `qwen2.5:3b` at 12,122.1 ms); ambiguous prompts escalate to optional Ollama.
- **Hybrid detection and policies:** combines Presidio, spaCy, regex/checksum rules and database URI detection (0.9333 F1 on 7 synthetic code/config snippets) with 8 deterministic recipient-specific YAML policies.
- **Approval-gated sharing packages:** classifies files into include, clean copy, exclude or manual review; locks `.env`, key and secret-bearing files and binds approvals to SHA-256 hashes.
- **Sanitization and verification:** neutralizes CSV formulas, rebuilds PDFs cleanly via ReportLab and reopens generated ZIP archives to run checks before enabling download.
- **Delivery:** 21 passing pytest tests, 2 passing Playwright E2E tests, zero npm audit vulnerabilities (`react-router-dom` 7.18.8), Docker Compose and passing GitHub Actions CI.

```mermaid
flowchart LR
    ws["Authorized folder"] --> api["FastAPI"]
    ui["React UI"] <--> api
    api --> router{"Smart intent<br/>router"}
    router -->|"Recognized"| tools["Security tools"]
    router -->|"Ambiguous"| llm["Local Ollama<br/>qwen2.5:3b"]
    llm --> tools
    tools --> det["Presidio + spaCy<br/>+ custom rules"]
    det --> pol["Deterministic policy<br/>engine (8 YAML)"]
    pol --> approve["Human approval<br/>manifest"]
    approve --> verify["Sanitize and verify<br/>ZIP output"]
```

**Limitations:** single-user loopback MVP, not enterprise DLP. Detection false negatives remain possible and passing checks does not guarantee zero sensitive data remains. Regenerated PDFs do not preserve original layout or images. No OCR, DOCX/XLSX or authentication.

[Repository](https://github.com/ansh62949/SafeShare-AI)

---

### 03 — PRSense AI

**A repository-aware pull-request reviewer built from a Spring Boot orchestrator and a FastAPI analysis service.**

**Problem:** reviewing a diff in isolation misses the conventions and context of the surrounding codebase.

![Spring Boot](https://img.shields.io/badge/Spring_Boot-17181B?style=flat-square&logo=springboot&logoColor=FFB000) ![FastAPI](https://img.shields.io/badge/FastAPI-17181B?style=flat-square&logo=fastapi&logoColor=FFB000) ![LangGraph](https://img.shields.io/badge/LangGraph-17181B?style=flat-square) ![pgvector](https://img.shields.io/badge/pgvector-17181B?style=flat-square&logo=postgresql&logoColor=FFB000) ![React](https://img.shields.io/badge/React-17181B?style=flat-square&logo=react&logoColor=FFB000)

- **Repository indexing:** code is chunked, embedded and retrieved from pgvector during review.
- **Specialized agents:** static analysis, security, architecture and style always run; up to eight more are chosen from the diff content and run concurrently.
- **Staged workflow:** LangGraph prepares context, runs agents, removes duplicate findings and writes a summary.
- **GitHub integration:** webhook intake, result callbacks and optional posting of the review.

```mermaid
flowchart LR
    gh["GitHub webhook"] --> spring["Spring Boot orchestration"]
    web["React app"] --> spring
    spring -->|"HTTP request"| fast["FastAPI analysis"]
    index["Repository indexing"] --> pg[("pgvector")]
    fast --> prepare["Prepare PR context"]
    pg --> prepare
    prepare --> agents["LangGraph review agents"]
    agents --> merge["Aggregate findings"]
    merge --> summary["Summarize"]
    summary -->|"HTTP callback"| spring
```

**Limitations:** webhook signatures are not verified, so the endpoint is not safe for sensitive production traffic. There is no durable message queue. If diff retrieval falls back and finds nothing, a placeholder diff can be reviewed.

[Repository](https://github.com/ansh62949/prsense-ai) · [Live demo](https://prsense-ai.vercel.app/) · [Spring API docs](https://prsense-ai-88yl.onrender.com/swagger-ui/index.html) · [FastAPI docs](https://prsense-ai-1-teia.onrender.com/docs)

---

### 04 — FlowInbox AI

**An email and calendar workspace where agents draft and propose, and people approve.**

**Problem:** triaging email takes time, but letting an agent send messages unchecked is risky.

![FastAPI](https://img.shields.io/badge/FastAPI-17181B?style=flat-square&logo=fastapi&logoColor=FFB000) ![LangGraph](https://img.shields.io/badge/LangGraph-17181B?style=flat-square) ![MCP](https://img.shields.io/badge/MCP-17181B?style=flat-square) ![Qdrant](https://img.shields.io/badge/Qdrant-17181B?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17181B?style=flat-square&logo=postgresql&logoColor=FFB000) ![React](https://img.shields.io/badge/React-17181B?style=flat-square&logo=react&logoColor=FFB000)

- **Classification and drafting:** needs-reply analysis returns a decision, confidence, reason and urgency.
- **Hybrid retrieval:** dense vector search and PostgreSQL `ILIKE` matching, merged with Reciprocal Rank Fusion.
- **Approval gate:** sending email and creating or updating events require explicit approval.
- **MCP tools:** exposed over HTTP and stdio.
- **Delivery:** user-isolation and approval tests, GitHub Actions workflows and Docker and Kubernetes configuration.

```mermaid
flowchart TB
    ui["React"] --> api["FastAPI"]
    mcp["MCP tools<br/>HTTP and stdio"] --> api
    api --> graph_["LangGraph workflow"]
    graph_ --> dense[("Qdrant in-memory<br/>dense search")]
    graph_ --> keyword[("PostgreSQL<br/>ILIKE matching")]
    dense --> rrf["Reciprocal Rank Fusion"]
    keyword --> rrf
    rrf --> draft["Classify and draft"]
    draft --> policy{"Consequential action?"}
    policy -->|"No"| response["Response"]
    policy -->|"Yes"| approval["Human approval"]
    approval -->|"Approved"| execute["Email or calendar action"]
```

**Limitations:** vector data is in-memory and not persisted. Redis and a Qdrant service appear in the infrastructure configuration, but the application does not connect to either. SSE transport is not implemented.

[Repository](https://github.com/ansh62949/FlowInbox) · [Live demo](https://flow-inbox.vercel.app/) · [Full-stack deployment](https://flowinbox-f93i.onrender.com)

---

## Engineering toolkit

| Area | Used in the featured projects |
| :--- | :--- |
| **Languages** | Python, Java, JavaScript, SQL |
| **AI and LLM** | LangGraph, RAG, MCP, embeddings, local inference, llama.cpp, GGUF |
| **Backend** | Spring Boot, Spring Security, FastAPI, REST APIs, JWT, asynchronous services |
| **Data and messaging** | PostgreSQL, pgvector, Qdrant, Redis GEO, Kafka |
| **Infrastructure** | Docker, Kubernetes manifests, GitHub Actions, Git |
| **Testing** | pytest, JUnit |

**Model work outside these four projects:** PyTorch, Transformers, PEFT, LoRA, QLoRA and computer vision (CLIP, Qwen2.5-VL).

## Achievements and learning

| Date | Milestone |
| :--- | :--- |
| 20 Feb 2025 | **Walmart Global Tech:** Advanced Software Engineering Job Simulation (Forage) |
| 20 Feb 2025 | **Hewlett Packard Enterprise:** Software Engineering Job Simulation (Forage) |
| 2025 | **Hack the Globe (GlobalSpark):** selected for Round 2 |
| 28 Mar 2026 | **Palo Alto Networks Cybersecurity Academy:** Network Security Fundamentals |
| 21 Sep 2026 | **Hugging Face Agents Course:** Certificate of Excellence |
| 23 Sep 2026 | **Claude Academy:** Claude Code in Action |
| Ongoing | **Problem solving:** 400+ DSA problems across LeetCode and Codeforces |

## GitHub activity

![GitHub statistics for ansh62949](https://github-readme-stats.vercel.app/api?username=ansh62949&show_icons=true&hide_border=true&bg_color=0B0B0C&title_color=FFB000&icon_color=FFB000&text_color=E8E6E1) ![Most used languages for ansh62949](https://github-readme-stats.vercel.app/api/top-langs/?username=ansh62949&layout=compact&hide_border=true&bg_color=0B0B0C&title_color=FFB000&text_color=E8E6E1)

![GitHub contribution streak for ansh62949](https://streak-stats.demolab.com?user=ansh62949&hide_border=true&background=0B0B0C&ring=FFB000&fire=FFB000&currStreakLabel=FFB000&currStreakNum=E8E6E1&sideNums=E8E6E1&sideLabels=E8E6E1&dates=9C9A94)

![Contribution activity graph for ansh62949](https://github-readme-activity-graph.vercel.app/graph?username=ansh62949&bg_color=0B0B0C&color=E8E6E1&line=FFB000&point=FFFFFF&hide_border=true)

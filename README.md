 
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0d1117,50:3a2a00,100:FFB000&height=230&section=header&text=Ansh%20Pathak&fontSize=62&fontColor=ffffff&fontAlignY=38&desc=AI%20%26%20Backend%20Engineer&descAlignY=58&descSize=22&animation=fadeIn" width="100%" alt="Ansh Pathak profile banner"/>

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=500&size=20&pause=1000&color=FFB000&center=true&vCenter=true&width=720&lines=LangGraph+%C2%B7+Multi-Agent+Workflows+%C2%B7+Hybrid+RAG;Spring+Boot+%C2%B7+Apache+Kafka+%C2%B7+Redis+GEO;FastAPI+%C2%B7+pgvector+%C2%B7+Qdrant+%C2%B7+MCP;PyTorch+%C2%B7+QLoRA+%C2%B7+Model+Evaluation" alt="Rotating technology highlights"/>

<br/><br/>

<a href="https://portfolio-zhir.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-FFB000?style=for-the-badge&logo=vercel&logoColor=0B0D10" alt="Portfolio"/></a>
<a href="https://www.linkedin.com/in/anshpathak/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://leetcode.com/u/ansh62949/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/></a>
<a href="mailto:ansh62949@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>

<br/><br/>

<i>B.Tech in Computer Science (Artificial Intelligence) · GL Bajaj Institute of Technology and Management · 2023–2027<br/>
Open to AI/LLM Engineering and Software Engineering opportunities.</i>

</div>

<br/>

## 👋 About

I build **AI/ML applications and backend systems**, with a focus on practical model experimentation, LLM-powered workflows, and API-driven products. I work with Python and PyTorch for model development and evaluation, and Java/Spring Boot and FastAPI for backend engineering.

- 🧠 **ML & Model Fine-tuning:** PyTorch, Transformers, CLIP, Qwen2.5-VL, PEFT, LoRA and QLoRA
- 🤖 **Generative AI:** LangGraph, multi-agent workflows, RAG, hybrid retrieval, embeddings and MCP
- ⚙️ **Backend Engineering:** Java, Spring Boot, Python, FastAPI, REST APIs, JWT and asynchronous services
- 🗄️ **Data & Messaging:** PostgreSQL, pgvector, Qdrant, Apache Kafka and Redis GEO
- ☸️ **Developer Tools:** Docker, Kubernetes manifests, GitHub Actions, Git and Linux
- 💬 **Areas I enjoy discussing:** model evaluation, fine-tuning, agent workflows, retrieval systems and backend architecture

<br/>

## 🚀 Featured projects

### 🥗 Nutrify — Indian food intelligence and nutrition estimation

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/React_18-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/> <img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Transformers"/> <img src="https://img.shields.io/badge/PEFT_%2F_QLoRA-FFB000?style=flat-square&labelColor=0d1117" alt="PEFT and QLoRA"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>

An Indian-food nutrition application with a React frontend and FastAPI backend. The application combines a food taxonomy and IFCT-based nutrition records with portion editing and recalculation. Its default demo mode uses a mock vision adapter; the fine-tuned Qwen experiment is separate from the application runtime.

```mermaid
flowchart LR
    UI["React UI<br/>Upload · Results · Corrections"] -->|REST| API["FastAPI backend"]
    API --> VAL["Image validation"]
    VAL --> MODE{"Configured vision adapter"}
    MODE --> MOCK["Mock demo adapter"]
    MODE --> OTHER["Separate vision integrations"]
    MOCK --> PIPE["Meal pipeline"]
    OTHER -. "adapter integrations; not the fine-tuned app model" .-> PIPE
    PIPE --> TAX["Food taxonomy"]
    TAX --> NUT["IFCT-based nutrition calculation"]
    NUT --> OUT["Nutrition estimates and ranges"]
    OUT --> UI
    UI -->|"Dish / weight correction"| NUT
```

- **Nutrition calculation:** calculates energy and macronutrients from per-100 g food records scaled by the selected portion weight, using a 72-dish Indian-food taxonomy.
- **Correction workflow:** the `/correct` API accepts dish and weight edits and recalculates the meal totals.
- **Model experimentation:** fine-tuned `Qwen2.5-VL-3B-Instruct` using 4-bit NF4 QLoRA, PEFT and LoRA on a Tesla T4.
- **Evaluation:** on a 125-image, 40-class holdout, Qwen constrained-decoding accuracy increased from **29.6% to 56.0%** after fine-tuning. A CLIP linear probe reached **66.4%** on the same holdout.
- **Evaluation caveat:** labels were keyword-derived from recipe titles, the images were single-dish thumbnails, and the experiment used one seed. These results do not establish multi-dish or portion-estimation accuracy on real meal photographs.
- **Runtime status:** the default demo adapter returns a fixed sample meal and does not perform image recognition. The fine-tuned Qwen adapter is not integrated into the application.

[**Source code**](https://github.com/ansh62949/Nutrify)

<br/>

### 🚗 HerRide — women-focused ride-hailing MVP

<img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 21"/> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/> <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Apache Kafka"/> <img src="https://img.shields.io/badge/Redis_GEO-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis GEO"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/React_18-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>

A ride-hailing MVP focused on women riders, with trip management, driver discovery, safety workflows and an admin dispatch interface.

```mermaid
flowchart TB
    subgraph CLIENTS["React clients"]
        RIDER["Rider interface"]
        DRIVER["Driver interface"]
        ADMIN["Admin safety / dispatch board"]
    end

    subgraph BACKEND["Spring Boot backend"]
        AUTH["Spring Security<br/>JWT for REST APIs"]
        TRIP["Trip and matching services"]
        SAFETY["Safety / SOS workflows"]
        WS["STOMP messaging"]
    end

    REDIS[("Redis GEO<br/>drivers:geo")]
    KAFKA[["Kafka event processing"]]
    DB[("PostgreSQL")]

    RIDER --> AUTH
    DRIVER --> AUTH
    ADMIN -.-> WS
    AUTH --> TRIP
    AUTH --> SAFETY
    TRIP --> REDIS
    TRIP --> DB
    TRIP --> KAFKA
    SAFETY --> DB
    SAFETY --> KAFKA
```

- **Backend services:** implemented trip and driver workflows using Java 21, Spring Boot, PostgreSQL and REST APIs.
- **Proximity search:** used Redis GEO with the `drivers:geo` key to find nearby drivers; the nearby-driver endpoint defaults to a 5 km radius, while trip matching uses a 10 km search radius.
- **Driver matching:** implemented a weighted matching flow using driver proximity and other driver attributes; see the service implementation for the scoring logic.
- **Event-driven workflows:** integrated Kafka for trip lifecycle events and related asynchronous processing.
- **Authentication:** implemented JWT-based REST authentication with refresh-token rotation.
- **Location-data qualification:** the current frontend demonstration sends simulated coordinates around Delhi; it should not be interpreted as live device-GPS tracking. STOMP/WebSocket authorization is not enforced to the same standard as the REST API.

[**Source code**](https://github.com/ansh62949/Herride) · [**Live demo**](https://herride-six.vercel.app/) · [**Swagger**](https://herride.onrender.com/swagger-ui.html)

<br/>

### 🤖 PRSense AI — repository-aware pull-request review

<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" alt="LangGraph"/> <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector"/> <img src="https://img.shields.io/badge/GitHub_Webhooks-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub webhooks"/>

A pull-request review application that combines a Spring Boot orchestration service with a Python FastAPI analysis service. The analysis workflow uses LangGraph and repository context retrieved from PostgreSQL/pgvector.

```mermaid
flowchart LR
    GH["GitHub PR event"] --> WH["Spring Boot webhook endpoint"]
    UI["Web application"] --> SB["Spring Boot API"]
    WH --> SB
    SB -->|"REST request"| FA["FastAPI analysis service"]
    FA --> PREP["Prepare PR context"]
    PREP --> AGENTS["LangGraph review workflow"]
    AGENTS <--> PG[("PostgreSQL + pgvector")]
    AGENTS --> SYN["Merge findings and synthesize summary"]
    SYN --> CB["Result callback"]
    CB --> SB
```

- **Two-service architecture:** Spring Boot handles application APIs, webhook intake and persistence, while FastAPI runs the AI review workflow.
- **Repository-aware retrieval:** stores code-context embeddings in PostgreSQL/pgvector and retrieves relevant repository context for review.
- **Agent orchestration:** uses LangGraph stages to prepare pull-request context, execute review agents, merge findings and synthesize a summary.
- **Conditional analysis:** the workflow includes core review agents and additional specialists selected according to the changed code.
- **Integration design:** the services communicate through direct HTTP requests and callbacks rather than a durable message queue.
- **Security qualification:** GitHub webhook signature verification is not implemented in the reviewed controller. Do not send sensitive production webhook traffic to this endpoint without adding verification and appropriate callback protection.
- **Telemetry qualification:** UI token/cost indicators are not authoritative measured usage metrics.

[**Source code**](https://github.com/ansh62949/prsense-ai) · [**Live demo**](https://prsense-ai.vercel.app/) · [**Spring Boot Swagger**](https://prsense-ai-1.onrender.com/swagger-ui/index.html) · [**FastAPI docs**](https://prsense-ai.onrender.com/docs)

<br/>

### 📬 FlowInbox AI — agentic email workspace

<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square" alt="LangGraph"/> <img src="https://img.shields.io/badge/MCP-6E56CF?style=flat-square" alt="MCP"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square" alt="Qdrant"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes"/>

[![CI](https://github.com/ansh62949/FlowInbox/actions/workflows/ci.yml/badge.svg)](https://github.com/ansh62949/FlowInbox/actions/workflows/ci.yml)
[![CD](https://github.com/ansh62949/FlowInbox/actions/workflows/cd.yml/badge.svg)](https://github.com/ansh62949/FlowInbox/actions/workflows/cd.yml)

An AI-assisted email workspace that uses LangGraph workflows to analyze email threads, retrieve relevant context and prepare replies. Consequential actions are gated by human approval.

```mermaid
flowchart TB
    UI["React frontend"] -->|"REST"| API["FastAPI backend"]
    API --> GRAPH["LangGraph workflow"]
    GRAPH --> ANALYSIS["Email analysis and reply drafting"]
    GRAPH --> RAG["Hybrid retrieval"]
    RAG --> VEC[("Qdrant dense retrieval")]
    RAG --> SQL[("PostgreSQL ILIKE keyword search")]
    VEC --> FUSION["Reciprocal Rank Fusion"]
    SQL --> FUSION
    FUSION --> GRAPH
    GRAPH --> APPROVAL{"Human approval"}
    APPROVAL -->|"Approved action"| TOOLS["Email / calendar tools"]
    APPROVAL -->|"Needs review"| PENDING["Pending approval request"]
    MCP["MCP tools<br/>HTTP and stdio"] -.-> API
```

- **Agent workflow:** orchestrates email understanding, planning, tool execution and response generation using LangGraph.
- **Hybrid retrieval:** combines dense Qdrant vector retrieval with PostgreSQL `ILIKE` keyword matching and merges ranked results using Reciprocal Rank Fusion (RRF).
- **Human-in-the-loop actions:** sending email and consequential calendar operations require an explicit approval step before execution.
- **Needs-reply classification:** produces a decision with confidence, reason and urgency fields.
- **MCP integration:** exposes tools through HTTP and stdio transports; SSE transport is not implemented.
- **Provider configuration:** supports Groq as the default provider and Gemini as an alternate provider, according to the configured provider selection.
- **Isolation and tests:** includes user-scoped access and approval-related tests. The backend test run reported 17 passing tests.
- **Deployment configuration:** includes Docker/Kubernetes manifests and GitHub Actions workflows. Redis is present in infrastructure configuration but is not used as an active application cache or broker; current vector-store clients are configured in memory and should not be described as durable persistent storage.

[**Source code**](https://github.com/ansh62949/FlowInbox) · [**Live demo**](https://flow-inbox.vercel.app/) · [**Full-stack deployment**](https://flowinbox-f93i.onrender.com)

<br/>

## 🛠️ Tech stack

| Area | Technologies |
|---|---|
| **Languages** | Python, Java, JavaScript, SQL |
| **ML & Deep Learning** | PyTorch, Transformers, Qwen2.5-VL, CLIP, PEFT, LoRA, QLoRA, 4-bit quantization |
| **LLMs & Agents** | LangGraph, agent workflows, prompt engineering, MCP, human-in-the-loop workflows |
| **RAG & Retrieval** | Hybrid retrieval, embeddings, Reciprocal Rank Fusion, Qdrant, pgvector |
| **Backend Engineering** | Spring Boot, Spring Security, FastAPI, REST APIs, asynchronous services, JWT |
| **Databases & Messaging** | PostgreSQL, Apache Kafka, Redis GEO |
| **DevOps & Tools** | Docker, Kubernetes manifests, GitHub Actions, CI workflows, Git, Linux |
| **Testing & Quality** | Pytest, unittest, Ruff, JUnit (project-level usage) |

<br/>

## 🏆 Achievements & certifications

- 🌍 **Hack the Globe 2025 (GlobalSpark):** selected for Round 2.
- 🧩 **Problem solving:** solved 400+ DSA problems across LeetCode and Codeforces.
- 🤗 **Hugging Face:** Agents Course — Certificate of Excellence (21 September 2026).
- 💻 **Claude Academy:** Claude Code in Action (23 September 2026).
- 🛡️ **Palo Alto Networks Cybersecurity Academy:** Network Security Fundamentals (28 March 2026).
- 🏢 **Walmart Global Tech:** Advanced Software Engineering Job Simulation, Forage (20 February 2025).
- 🏢 **Hewlett Packard Enterprise:** Software Engineering Job Simulation, Forage (20 February 2025).

<br/>

## 📊 GitHub activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=ansh62949&show_icons=true&theme=tokyonight&hide_border=true&border_radius=10" width="48%" alt="GitHub statistics"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ansh62949&layout=compact&theme=tokyonight&hide_border=true&border_radius=10" width="48%" alt="Most used languages"/>

<img src="https://streak-stats.demolab.com?user=ansh62949&theme=tokyonight&hide_border=true&border_radius=10" alt="GitHub contribution streak"/>

</div>

---

<div align="center">

<i>Building practical AI systems and reliable backend applications, one iteration at a time.</i>

</div>


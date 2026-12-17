# Hi, I'm Mrudula 👋

**I build AI systems and the backends that keep them running.**

MS Computer Science at Arizona State University (accelerated 4+1, BS May 2026, 4.0 GPA). AI Engineer Intern at Mach-AI. Tempe, AZ, open to relocate.

[**Portfolio**](https://mrudulaeluri.github.io) · [Resume](https://mrudulaeluri.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/mrudulaeluri/) · [Email](mailto:mrudulaeluri@gmail.com)

I'm looking for **full-time and internship roles in AI and backend engineering.**

---

### What I care about

I like problems where "it works on my laptop" isn't good enough. My projects usually end the same way: I try to break the system on purpose, measure what happens, and write down what held up and what didn't. Chaos tests, crash-recovery runs, adversarial evals and real benchmarks are how I know something works.

### Right now

- **AI Engineer Intern at Mach-AI (DealPilot).** I shipped a production LLM feature that scores and summarizes leads across 1.2M+ business records, with zero parsing failures across 2,000+ replayed responses and 60% fewer unnecessary LLM calls.
- **Graduate Teaching Assistant at ASU.** I mentor 100 graduate students across 25 project teams on system design.
- **Academic Officer at The AI Society at ASU.** I co-lead the AI workshop series for 80+ students.

Before that, I was a Software Engineer Intern at Evolve HealthTech Solutions, building authentication, role-based access and PostgreSQL performance work for a healthcare platform.

---

### Featured work

Each project has a full write-up on my portfolio: the problem, the design decisions, the results and the bugs I hit along the way.

| Project | What it does | Proof | Links |
|---|---|---|---|
| **SeatSafe** | Fault-tolerant ticket booking in Go: sharded, Raft-replicated, two-phase commit across shards | 6,000 bookings/s at 7.7 ms p99; 500 of 500 chaos runs on AWS with zero double bookings | [Write-up](https://mrudulaeluri.github.io/projects/seatsafe) · [Code](https://github.com/quorum-crew/seatsafe) |
| **Enterprise AI Copilot** | Permission-aware AI assistant over Google Drive, Slack and PostgreSQL, built with LangGraph and MCP | 0 permission leaks across 400 adversarial questions; 92% answer accuracy | [Write-up](https://mrudulaeluri.github.io/projects/enterprise-ai-copilot) |
| **Scalable Commerce Engine** | Java microservices that never lose an order, plus an AI log system that explains failures | 0 lost or duplicated orders across 150 chaos runs; 94% of injected failures detected | [Write-up](https://mrudulaeluri.github.io/projects/scalable-commerce-engine) |
| **ClinicalRAG** | A cost-aware planner that picks which clinical sources a RAG system should query, and in what order | 2.1x answer accuracy over query-all RAG with 78% fewer tokens | [Write-up](https://mrudulaeluri.github.io/projects/clinicalrag) · [Code](https://github.com/clinrag-lab/ClinicalRAG-retrieval-planner) |
| **Market Simulator** | C++ order book replaying real NASDAQ data, with a Python backtester on top | 85 ns p50 matching; 0 mismatches across 50M fuzzed orders | [Write-up](https://mrudulaeluri.github.io/projects/market-simulator) |
| **Database Storage Engine** | Crash-safe B+ tree storage engine in C++ with a write-ahead log and MVCC | 0 failures across 2,000 random crash-and-recover runs | [Write-up](https://mrudulaeluri.github.io/projects/database-storage-engine) |
| **Train-and-Serve LLM** | GPT-style models trained on A100s, then served from my own inference server | 42% model FLOPs utilization; 91% of linear scaling on 4 GPUs | [Write-up](https://mrudulaeluri.github.io/projects/train-and-serve-llm) |
| **Linux Kernel Modules** | A block-device driver and a zombie-process reaper in C, tested under KASAN, lockdep and kmemleak | 4,228 → 0 kernel memory leaks | [Write-up](https://mrudulaeluri.github.io/projects/linux-kernel-modules) · [Driver](https://github.com/mrudulaeluri/linux-kernel-ioctl-module) · [Reaper](https://github.com/mrudulaeluri/linux-zombie-process-killer) |

**More on the portfolio:** [SkillLedger](https://mrudulaeluri.github.io/projects/skillledger) (tamper-evident career verification) · [PatientConnect360](https://mrudulaeluri.github.io/projects/patientconnect360) (role-secured patient portal, 1,091 tests in CI) · [Rap Sheet](https://mrudulaeluri.github.io/projects/rap-sheet) (FDA safety records by text message) · [Freebie Radar](https://mrudulaeluri.github.io/projects/freebie-radar) (consent-first student agents) · [Carryover](https://mrudulaeluri.github.io/projects/carryover) (daily living support for autistic adults) · [Hotel Data Warehouse](https://mrudulaeluri.github.io/projects/hotel-data-warehouse) (one star schema on four warehouses) · [RAG Systems Survey](https://mrudulaeluri.github.io/projects/rag-systems-survey) (survey paper)

---

### Toolbox

- **Languages:** Python, Java, Go, TypeScript, JavaScript, SQL, C, C++
- **AI and ML:** PyTorch, Hugging Face Transformers, LangGraph, MCP, RAG, pgvector, FAISS, scikit-learn, LightGBM, Amazon Bedrock
- **Backend and web:** FastAPI, Spring Boot, Node.js, Express, gRPC, Kafka, Raft, React, Next.js, REST APIs
- **Data and cloud:** PostgreSQL, Redis, DuckDB, AWS, Docker, Kubernetes, Terraform, GitHub Actions
- **Testing:** pytest, JUnit, Jest, Cypress, k6, chaos testing, linearizability checking, CI eval gates

---

### Beyond the code

- 🥈 **2nd place, DevHacks 2026** at ASU, with Freebie Radar
- **Selected team, North American AI Challenge 2026**, with Carryover
- **Hacker, HackPrinceton Fall 2026**, with Rap Sheet
- **Volunteer, AI Engineer World's Fair 2026**
- **Dean's List** every semester

> *"Make it work, make it right, make it fast."* (Kent Beck)

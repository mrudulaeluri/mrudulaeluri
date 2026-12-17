# Hi, I'm Mrudula

**I build AI systems and the backends that keep them running.**

MS in Computer Science at Arizona State University (Dec 2027), 4.0 GPA. AI Engineer Intern at Mach-AI. Based in Tempe, AZ, and open to relocating.

[**Portfolio**](https://mrudulaeluri.github.io) · [Resume](https://mrudulaeluri.github.io/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/mrudulaeluri/) · [Email](mailto:mrudulaeluri@gmail.com)

I'm looking for **2027 internships and full-time roles in software, backend and AI engineering.**

---

### How I work

I like problems where "it works on my laptop" isn't good enough. I try to break my systems on purpose, measure what happens, and write down what held up and what didn't. Chaos tests, crash recovery, adversarial evals and real benchmarks are how I know something works.

### Right now

- **AI Engineer Intern at Mach-AI (DealPilot).** Shipped a production LLM feature that scores and summarizes leads across 1.2M+ business records, with zero parsing failures across 2,000+ replayed responses and 60% fewer unnecessary LLM calls.
- **Graduate Teaching Assistant at ASU.** Mentoring 100 graduate students across 25 project teams on system design.
- **Academic Officer at The AI Society at ASU.** Co-leading the AI workshop series for 80+ students.

Previously: Software Engineer Intern at Evolve HealthTech Solutions, working on authentication, role-based access and PostgreSQL performance for a healthcare platform.

---

### Featured work

Each project has a full write-up on my portfolio covering the problem, the design decisions, the results and the bugs I hit.

| Project | What it does | Results | Links |
|---|---|---|---|
| **SeatSafe** | Fault-tolerant ticket booking in Go: sharded, Raft-replicated, with two-phase commit across shards | 6,000 bookings/s at 7.7 ms p99 on AWS; 500 of 500 chaos runs with zero double bookings | [Write-up](https://mrudulaeluri.github.io/projects/seatsafe) · [Code](https://github.com/quorum-crew/seatsafe) |
| **ClinicalRAG** | A cost-aware planner that decides which clinical sources a RAG system should query, and in what order | 2.1x answer accuracy over query-all RAG with 78% fewer tokens; planning 50x faster than an LLM router | [Write-up](https://mrudulaeluri.github.io/projects/clinicalrag) · [Code](https://github.com/clinrag-lab/ClinicalRAG-retrieval-planner) |
| **Rap Sheet** | A medical device's FDA safety record by text message, built over 420,167 FDA reports | 0.93 precision finding deaths filed under the wrong category, on a blind hand-checked set | [Write-up](https://mrudulaeluri.github.io/projects/rap-sheet) · [Code](https://github.com/HackathonPrinceton/rapsheet) |
| **PatientConnect360** | A role-secured patient portal for home-health care, with four roles over shared patient data | 1,091 tests in CI; 21 security bugs fixed; admin dashboard 51x faster | [Write-up](https://mrudulaeluri.github.io/projects/patientconnect360) · [Code](https://github.com/mrudulaeluri/PatientConnect360) |
| **SkillLedger** | Tamper-evident career verification, with a hash-chained ledger enforced by PostgreSQL triggers | 0 chain forks under 64 concurrent approvals; deep feed pages 172x faster | [Write-up](https://mrudulaeluri.github.io/projects/skillledger) · [Code](https://github.com/mrudulaeluri/skillledger) |
| **Linux Kernel Modules** | A block-device driver and a zombie-process reaper in C, tested under KASAN, lockdep and kmemleak | 4,228 → 0 kernel memory leaks; 1 MiB writes from 0.6 to 769 MB/s | [Write-up](https://mrudulaeluri.github.io/projects/linux-kernel-modules) · [Driver](https://github.com/mrudulaeluri/linux-kernel-ioctl-module) · [Reaper](https://github.com/mrudulaeluri/linux-zombie-process-killer) |

**Also on the portfolio:** [Freebie Radar](https://mrudulaeluri.github.io/projects/freebie-radar) (consent-first student agents) · [Carryover](https://mrudulaeluri.github.io/projects/carryover) (adaptive help for everyday life skills) · [RAG Systems Survey](https://mrudulaeluri.github.io/projects/rag-systems-survey) (survey paper)

### Currently building

- **Enterprise AI Copilot:** a permission-aware AI assistant over Google Drive, Slack and PostgreSQL, built with LangGraph and MCP
- **Scalable Commerce Engine:** Java microservices that never lose an order, plus a log system that explains failures
- **Train-and-Serve LLM:** GPT-style models trained on A100s and served from my own inference server
- **Database Storage Engine:** a crash-safe B+ tree storage engine in C++ with a write-ahead log and MVCC
- **Market Simulator:** a C++ order book replaying real NASDAQ data, with a Python backtester
- **Hotel Data Warehouse:** one star schema loaded into Redshift, Snowflake, ClickHouse and DuckDB

---

### Toolbox

- **Languages:** Python, Java, Go, TypeScript, JavaScript, SQL, C, C++
- **AI and ML:** PyTorch, Hugging Face Transformers, LangGraph, MCP, RAG, pgvector, FAISS, scikit-learn, Amazon Bedrock
- **Backend and web:** FastAPI, Spring Boot, Node.js, Express, gRPC, Kafka, Raft, React, Next.js, REST APIs
- **Data and cloud:** PostgreSQL, Redis, DuckDB, AWS, Docker, Kubernetes, Terraform, GitHub Actions
- **Testing:** pytest, JUnit, Jest, Cypress, k6, chaos testing, linearizability checking

---

### Recognition

- **2nd place, DevHacks 2026** at ASU, with Freebie Radar
- **Selected team, North American AI Challenge 2026**, with Carryover
- **HackPrinceton Fall 2026**, with Rap Sheet
- **Volunteer, AI Engineer World's Fair 2026**
- **Outstanding Online Course Assistance Award**, ASU
- **Dean's List**, every semester

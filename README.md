# Sungyong Cho

**Software Engineer - Applied AI & ML Infrastructure**

I build and deploy AI applications and the software around them.

My work spans model serving, distributed training, retrieval-augmented generation, and backend systems. Previously, I worked on reinforcement-learning infrastructure as an AI Software Engineering Intern at [InstaDeep](https://www.instadeep.com/) and computer-vision rendering pipelines as a Software Engineering Intern at [Prophesee](https://www.prophesee.ai/). I studied software engineering at 42 Paris.

## Selected projects

### [Second Brain](https://github.com/sungyongcho/second-brain)

Local-first, governed cross-agent memory. One binary keeps an Obsidian-compatible Markdown vault in Git, indexes it in SQLite, and serves coding agents over MCP.

- Evolved organically from daily multi-agent use: started as a Markdown vault opened in Obsidian, cut an LLM-extracted graph and default semantic search after measurements, replaced a stalled Python/PostgreSQL service with one local binary, and iterated through five releases from live friction.
- Single-writer core with schema checks, one Git commit per turn, and human-gated approval diffs in a terminal or a non-terminal loopback viewer.
- Two-stage retrieval (BM25 + Personalized PageRank over wikilinks) and sub-10 ms index-only session hooks.
- I own the architecture, governance and verification gates (500+ tests on Linux and macOS, 30-question retrieval set, latency gate); coding agents implemented the Rust codebase under my direction.

### French Study · [Live demo](https://sungyongcho.com/french-study/demo)

A personal French-learning app (student and teacher views). The public demo runs the real interface on invented data and walks through the architecture.

- Turns weekly homework, class notes and highlighted words into day-by-day plans, drills and voiced vocabulary.
- Keeps the LLM strictly to drafting: server-side Python checks validate every draft and nothing is saved until I confirm.
- Built with Next.js/TypeScript, Supabase Postgres with row-level security, Cloudflare Workers + R2 signed access, and Python automation on Oracle Cloud (1,100+ automated tests).

### [DocReview RAG](https://github.com/sungyongcho/docreview-rag) · [Live demo](https://sungyongcho.com/docreview-rag/)

A deployed bilingual question-answering service for SEC 10-K and Korean DART filings.

- PostgreSQL/pgvector hybrid retrieval with source-linked answers and source-span citation checks.
- Retrieval evaluation and ablation runs, with token and cost limits for model calls.
- A tool-calling agent loop on the OpenAI API that answers only with checked citations, under iteration, token and cost budgets.
- FastAPI streaming backend and a Next.js interface.

### [Gomoku](https://github.com/sungyongcho/gomoku) · [Play](https://sungyongcho.com/gomoku)

A playable Gomoku with two AI engines, built as a two-person 42 project with [Woolim Park](https://github.com/woolimi).

- AlphaZero-style PyTorch self-play and arena evaluation, distributed with Ray and accelerated with C++ MCTS through pybind11.
- A separate C++ Minimax engine (alpha-beta, transposition table, killer moves, iterative deepening) that meets the project's 0.5 s average move-time limit, plus a PVS hard mode.
- C++ and FastAPI WebSocket servers; both engines run in Docker behind a Cloudflare Worker (AlphaZero on Google Cloud, Minimax on Oracle Cloud).
- I designed the hard-mode evaluation, which Woolim mostly implemented; the game UI is Woolim's.

## Open-source contributions

- [pingdotgg/t3code](https://github.com/pingdotgg/t3code): merged server fix ([#37225](https://github.com/pingdotgg/t3code/pull/37225)) ensuring delegated task results still reach the parent session when the first update fails.
- [AprilNEA/OpenLogi](https://github.com/AprilNEA/OpenLogi): diagnosed and merged a fix for a Linux GNOME observer leaking a Unix socket per renewal ([#1418](https://github.com/AprilNEA/OpenLogi/pull/1418)), plus Super/Meta modifier support ([#1387](https://github.com/AprilNEA/OpenLogi/pull/1387)).
- [robotlog/YourTune](https://github.com/robotlog/YourTune): 10 merged PRs covering a GNOME Shell mini-player extension, API server WebSocket state preservation, playback fixes and Linux XDG autostart.

## Systems foundations

- [webserv](https://github.com/sungyongcho/webserv): C++98 HTTP/1.1 server (42 team project) - kqueue event loop, non-blocking sockets, CGI through fork/execve.
- [cloud-1](https://github.com/sungyongcho/cloud-1): pair project - Ansible roles that deploy a teammate's Docker Compose WordPress stack (Nginx TLS, MariaDB) to a remote Ubuntu host, started at boot by systemd.
- [ft_services](https://github.com/sungyongcho/ft_services): Minikube lab - eight Alpine-based services, five behind MetalLB, Nginx TLS, Telegraf → InfluxDB → Grafana.
- [kfs](https://github.com/sungyongcho/kfs): bootable i386 kernel with a partner - GDT/IDT and IRQs, PS/2 keyboard, a small shell, freestanding libc, ISO/QEMU build.

## Technologies

| Area | Technologies |
| --- | --- |
| Programming | Python, C++, TypeScript, SQL |
| AI & ML Systems | PyTorch, TensorFlow Serving, Ray, RAG, Retrieval Evaluation, OpenAI API |
| Backend & Data | FastAPI, REST APIs, gRPC, Protobuf, PostgreSQL, pgvector, Spark |
| Cloud & Infrastructure | AWS, Google Cloud (GCP), Docker, Kubernetes, Linux |
| Tooling & Delivery | Agentic coding (Claude Code, Codex), MCP, Git, GitHub Actions (CI/CD), Agile/Scrum |
| Web | Next.js, WebSocket |

## Certifications

AWS Certified Solutions Architect - Associate (Mar 2026) · AWS Certified AI Practitioner (Jan 2026) · Google ML Bootcamp - Deep Learning Specialization (Oct 2023)

## Connect

Based in Paris, France. Open to software engineering, applied AI, ML infrastructure, and backend opportunities in France and across Europe.

[Portfolio](https://sungyongcho.com/projects/) · [Resume](https://sungyongcho.com/resume/) · [LinkedIn](https://www.linkedin.com/in/sungyongcho/) · [Email](mailto:here@sungyongcho.com)

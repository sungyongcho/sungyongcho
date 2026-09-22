# Sungyong Cho

**Software Engineer — Applied AI & ML Infrastructure**

I build and deploy AI applications and the software around them.

My work spans model serving, distributed training, retrieval-augmented generation, and backend systems. Previously, I worked on reinforcement-learning infrastructure as an AI Software Engineering Intern at [InstaDeep](https://www.instadeep.com/) and computer-vision rendering pipelines as a Software Engineering Intern at [Prophesee](https://www.prophesee.ai/). I studied software engineering at 42 Paris.

## Selected projects

### [DocReview RAG](https://github.com/sungyongcho/docreview-rag) · [Live demo](https://sungyongcho.com/docreview-rag/)

A deployed bilingual question-answering service for SEC 10-K and Korean DART filings.

- PostgreSQL/pgvector hybrid retrieval with source-linked answers and source-span citation checks.
- Retrieval evaluation and ablation runs, with token and cost limits for model calls.
- FastAPI streaming backend and a Next.js interface.

### [Gomoku](https://github.com/sungyongcho/gomoku) · [Play](https://sungyongcho.com/gomoku)

A playable AI game with two distinct engines and a distributed training pipeline.

- AlphaZero-style PyTorch self-play and arena evaluation, distributed with Ray and accelerated with C++ MCTS through pybind11.
- A separate C++ Minimax engine with alpha-beta pruning, principal variation search, and transposition tables.
- TypeScript web interface with WebSocket gameplay, deployed on Google Cloud with Docker and Cloudflare Workers routing.

## Systems foundations

- [webserv](https://github.com/sungyongcho/webserv) — C++98 HTTP/1.1 server with non-blocking I/O, poll/kqueue multiplexing, and CGI execution.
- [cloud-1](https://github.com/sungyongcho/cloud-1) — Linux deployment with Ansible, Docker Compose, Nginx TLS, and persistent database storage.
- [ft_services](https://github.com/sungyongcho/ft_services) — Multi-service Kubernetes lab with health checks and Grafana-based monitoring.
- [kfs](https://github.com/sungyongcho/kfs) — Bootable x86 kernel with interrupt handling, a minimal libc, and a QEMU build workflow.

## Technologies

| Area | Technologies |
| --- | --- |
| Programming | Python, C++, TypeScript, SQL |
| AI & ML Systems | PyTorch, TensorFlow Serving, Ray, RAG, Retrieval Evaluation |
| Backend & Data | FastAPI, gRPC, Protobuf, PostgreSQL, pgvector, Spark |
| Cloud & Infrastructure | AWS, Google Cloud (GCP), Docker, Kubernetes, Linux |
| Tooling & Delivery | Claude Code, Codex, ChatGPT, MCP, GitHub Actions |
| Web | Next.js, WebSocket |

## Connect

Based in Paris, France. Open to software engineering, applied AI, ML infrastructure, and backend opportunities in France and across Europe.

[Portfolio](https://sungyongcho.com/projects/) · [Resume](https://sungyongcho.com/resume/) · [LinkedIn](https://www.linkedin.com/in/sungyongcho/) · [Email](mailto:here@sungyongcho.com)

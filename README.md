# Ali Akbar

**Software Engineer — Distributed Systems & AI Engineering**

Software Engineer at Ververica (the original creators of Apache Flink), researching GraalVM Native Image compilation for Flink — reducing startup latency and memory footprint for cloud-native stream processing. Pursuing an MSc in AI Engineering at the University of Passau. Background in fintech and payments engineering: reduced latency by 30% in a C++ trading engine and built fraud-detection pipelines processing 10M+ transactions/day.


## Research: Master's Thesis

### Island-Model Parallelism with Asynchronous LLM Guidance for Python Test Generation

Master's thesis, AI Engineering, University of Passau, Chair of Software Engineering II (supervisor Prof. Dr. Gordon Fraser, advisor Lukas Krodinger), December 2026.

Search-based test generators that ask an LLM for help stop and wait for every answer: synchronous DynaCodaMOSA was blocked for 64 % of its search time. I built pDynaCodaMOSA, eight DynaMOSA islands that keep searching while one asynchronous LLM worker sends each island test cases for its least-covered code. It reached 85.3 % branch coverage, the highest of the configurations evaluated and 8.1 points above the synchronous design, whose final coverage it reached a median of 188 seconds earlier. The work is merged into [Pynguin](https://github.com/se2p/pynguin), the open-source Python test generator.

**What I built** (merge commits on Pynguin's public mirror)

- LLDynaMOSA: CodaMOSA-style LLM stall recovery on DynaMOSA ([!447](https://github.com/se2p/pynguin/commit/c700028a2d50a4ce5d4f6fb2ca259f8b8e64dfdf))
- The [island model](https://github.com/se2p/pynguin/tree/main/src/pynguin/islands) with goal-triggered migration and the asynchronous LLM worker ([!517](https://github.com/se2p/pynguin/commit/eefbdf02ac7de0d05bd98428e11c15f25f21ef3d))
- Parsing of LLM test cases and LLM usage statistics ([!535](https://github.com/se2p/pynguin/commit/213c7c0cabe74f59ad68dd32a736f0303f5c8251))
- Distinct island seeds and search-effort statistics ([!544](https://github.com/se2p/pynguin/commit/64e14dd67ea6adea2ab5cc725d77a1e234123425))
- Robustness measures for island runs ([!552](https://github.com/se2p/pynguin/commit/422c6b8edc64ac213d4df55f5febd25297153835))
- Corrections and options from the experiments ([!584](https://github.com/se2p/pynguin/commit/8d5c6bb1357eb64c1f2da36ebc248317a4395b34), [!585](https://github.com/se2p/pynguin/commit/58b08145fa89dc55d78fd19c9e6e11785e7ad79b), [!586](https://github.com/se2p/pynguin/commit/626f11bc57fd49d939c0eb0ed752bb9ca349cc9d), [!587](https://github.com/se2p/pynguin/commit/f18e0f486615395c0f37d04724136d4792469284), [!588](https://github.com/se2p/pynguin/commit/9b42be03ae80cd4f02ed557a8fe8deb5757d07fd), [!589](https://github.com/se2p/pynguin/commit/d491385c13ac28916c657c5c9df70d57a4e4c0cb), [!590](https://github.com/se2p/pynguin/commit/bbcb397e4ec56252432deae39efce265e10f2467)) and corrections of the asynchronous mode ([!601](https://github.com/se2p/pynguin/commit/37492c88b48fc5e37b43d18778e8cc17b3ac61c2), merged in a changed form by Lukas Krodinger)

**Evaluation:** tuning study plus held-out evaluation on 389 modules of the CodaMOSA benchmark, about 123,000 runs, self-hosted Qwen3-Coder on vLLM.

`Python` `Search-Based Software Testing` `LLMs` `Multiprocessing` `asyncio` `vLLM` `SLURM` `Open Source Contribution`

## Selected Engineering Work

### [AI Object Counting Platform](https://github.com/AliAkbarBaloch/AI-Object-Counting-Platform)

A configurable object-counting service (Segment Anything + ResNet-50 few-shot classification) with a three-stage misuse-resistant safety gate, a Vision Transformer safety classifier trained through a GPU-backed GitLab CI pipeline, and ~20 Prometheus/Grafana metrics for pipeline observability.

`Python` `Flask` `PyTorch` `MongoDB` `Prometheus / Grafana` `GitLab CI`

### [HALO — Human-Agent Loop Orchestrator](https://github.com/AliAkbarBaloch/Human-Agent-Collaboration)

A supervised multi-agent task execution platform extending Microsoft's Magentic-UI architecture with an adaptive human-oversight framework, evaluated across a 22-scenario benchmark as a research seminar project.

`Python` `AutoGen` `TypeScript / React` `Docker`

### [Deutsch Buddy](https://github.com/AliAkbarBaloch/Student-Assistant-Deutsch-Sprache)

A German conversation-practice agent with streaming text chat, real-time WebRTC voice calls, and pronunciation scoring, with every reply's vocabulary constrained to the learner's CEFR level via a 6,377-entry sampling system.

`Python` `FastAPI` `React` `TypeScript` `LiveKit`

### [School Praktikum Planning System](https://github.com/AliAkbarBaloch/School-Praktikum-Planning-System)

A rule-based allocation planner matching practicum teachers to placement demand across subject, zone, and workload constraints, with a review/adjustment UI, JWT-secured REST API, and a 77-file automated test suite — built by a five-person team at the University of Passau.

`Java` `Spring Boot` `React` `TypeScript` `Docker`

### [Time Tracker App](https://github.com/AliAkbarBaloch/Time-Tracker-App)

A full-stack time-tracking application with JWT auth, service-layer-enforced authorization, nested shareable projects, and a CI pipeline gated on ≥90% backend/frontend coverage plus 31 Playwright end-to-end specs.

`Java` `Spring Boot` `Spring Security` `React` `Playwright`

### [E-Commerce Product Management System](https://github.com/AliAkbarBaloch/E-Commerce_Product_Management_System)

A Spring Boot admin system for product, category, and price-history data with a self-referential category hierarchy and Redis caching infrastructure wired end-to-end and deliberately disabled behind a documented design decision.

`Java` `Spring Boot` `Spring Data JPA` `Redis`

## Technical Focus

**Backend**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

**Distributed & Data Systems**

![Apache Flink](https://img.shields.io/badge/Apache%20Flink-E6526F?style=for-the-badge&logo=apacheflink&logoColor=white)
![GraalVM](https://img.shields.io/badge/GraalVM-FF3E00?style=for-the-badge)

**AI Engineering**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

**Infrastructure**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

## Currently Exploring

GraalVM Native Image trade-offs — startup latency, memory footprint, JIT-vs-AOT performance — for Apache Flink's distributed runtime.

## GitHub Activity

<img height="165" src="./profile/stats.svg" alt="Ali Akbar's GitHub stats" />
<img height="165" src="./profile/top-langs.svg" alt="Ali Akbar's most-used languages by repository bytes" />

## Connect

<a href="https://www.linkedin.com/in/aliakbarbaloch/" target="_blank">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn" />
</a>
<a href="mailto:alibaloch3871@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>

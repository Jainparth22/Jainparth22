# Parth Jain

Backend and ML engineer. B.Tech CSE from VIT Bhopal (provisional degree; final degree May 2027), also completing a BS in Data Science at IIT Madras. Available to join immediately.

**Portfolio:** [porfoliosample-zeta.vercel.app](https://porfoliosample-zeta.vercel.app/)  |  [LinkedIn](https://www.linkedin.com/in/jainparth22)  |  [Email](mailto:parthjain0722@gmail.com)

> Most students build for the happy path. I build for edge cases, race conditions, and partial failures.

I build backend services that stay correct under concurrency and keep running when a dependency fails, and ML systems whose results I can defend with an experiment log. I am looking for SDE, backend, or ML-focused engineering roles at teams that care about system design and reliability.

## Main projects

| Project | What it is | Stack | Links |
|---|---|---|---|
| **Placement Portal** | Campus hiring platform for students, companies and admins. 58 documented API paths, rotating refresh tokens, versioned Redis caching, Celery jobs with a dead-letter list, 249 tests. | Flask, Vue 3, SQLAlchemy, Redis, Celery | [Code](https://github.com/Jainparth22/PlacementPortalApp) |
| **Healthcare Appointment Manager** | Clinic booking where conditional updates stop two patients taking one slot, and a stale cancel or reschedule cannot free another booking. AI summaries with a fallback, email outbox, Google Calendar sync. 59 tests. | FastAPI, PostgreSQL, Redis, Celery, Docker | [Code](https://github.com/Jainparth22/Healthcare-Appointment-Follow-up-Manager) |
| **InventoryPro** | Inventory app where each order or batch step and its stock change happen in one transaction, so simultaneous requests cannot oversell. Recharts dashboards, 9 API tests. | Next.js, TypeScript, Prisma, PostgreSQL | [Code](https://github.com/Jainparth22/Inventory-app) / [Live](https://inventory-parth.vercel.app) (login on request) |

## Machine learning

| Project | Result |
|---|---|
| [Smart MCQ Solver](https://github.com/Jainparth22/SmartMCQsolver) | Compared neural, stacked, fine-tuned and LLM approaches on 5-option science questions. Near-duplicate rows pushed random-split scores up to 0.99; with them grouped, the small models reached about 0.57 MAP@3 and Qwen2.5-1.5B letter scoring, with no training, 0.87 on a 500-question sample when averaged over five orders of the options. Retrieved Wikipedia passages helped a little (0.81 to 0.85); a redesigned network and text processing did not. |
| [FinSight AI](https://github.com/Jainparth22/Langchain-Workshop) | Multi-agent Q&A demo over fictional financial reports: LangGraph with tool calling and a critic step, BM25 plus FAISS with reranking, FastAPI web app with chat history. |
| [Toxic comment classifier](https://github.com/Jainparth22/MLtextclassificationpipeline) | 0.826 Macro F1, top ~150 of 600+ teams, classical ML only. Stacking beat voting; SMOTE tested and rejected. |
| [Solari demand forecasting](https://github.com/Jainparth22/Cerebal-ross-store-sales-problem) | 42-day demand forecasts for 1,115 hubs with LightGBM; 0.122 RMSLE against 0.142 for a seasonal median on held-back weeks. FastAPI and CI. |
| [Resume and job match analyzer](https://huggingface.co/spaces/parthjain/ResumeAnalyser) | Live on Hugging Face Spaces, with [code](https://github.com/Jainparth22/Resumeanalyser). BGE retrieval, cross-encoder reranking and per-requirement evidence; one shared model instance cut inference memory by about 50%. |

## System design

[hld-distributed-systems-portfolio](https://github.com/Jainparth22/hld-distributed-systems-portfolio) holds five runnable services, each also its own repo.

| Service | Pattern |
|---|---|
| [URL shortener](https://github.com/Jainparth22/distributed-url-shortener) | Base62 codes, LRU cache with single-flight, JWT |
| [Rate limiter](https://github.com/Jainparth22/distributed-rate-limiter) | Five algorithms, Redis or in-memory, fail-open or fail-closed |
| [Real-time chat](https://github.com/Jainparth22/scalable-realtime-chat) | WebSockets, Redis-assigned ordering and history, Pub/Sub signalling, resume after disconnect |
| [News feed](https://github.com/Jainparth22/scalable-newsfeed-system) | Push, pull and hybrid fan-out, cursor pagination |
| [Ticket booking](https://github.com/Jainparth22/high-concurrency-ticket-booking) | Optimistic locking, expiring holds, saga with compensation |

These run locally; payments and some storage are simulated.

## Other projects

- [BeatKeeper](https://github.com/Jainparth22/MayaCardio): crash-safe, offline-first capture of two 400 Hz sensors, with a chaos test and loss auditor. Synthetic data, tested on a PC, built with AI assistance.
- [Hospital Management](https://github.com/Jainparth22/Hospital-Management-App-HMA): role-based appointment system with overlap-safe booking, background reports and a simulated payment screen (Flask, Vue, Redis, Celery).
- [Household Services](https://github.com/Jainparth22/Household-Services-Application-HSA): service marketplace with customer, professional and admin roles, an approval workflow and background exports (Flask, Vue, Redis, Celery).

## How I work

- **Concurrency.** Compare-and-set state changes and idempotency keys instead of heavy table locks.
- **Resilience.** If Redis, a queue or an LLM is down, the core flow degrades to a simpler path instead of failing.
- **Experiments.** I keep negative results, because they usually explain the final number.
- **Documentation.** Design notes and READMEs state what is simulated and what is production.

## Stack

- **Languages:** Python, C++, C, Java, TypeScript, JavaScript, SQL
- **Backend:** FastAPI, Flask, SQLAlchemy, Celery, Redis, PostgreSQL, SQLite, JWT, WebSockets
- **ML and AI:** PyTorch, scikit-learn, LightGBM, XGBoost, Hugging Face, Sentence-Transformers, LangChain, LangGraph, FAISS, Weights & Biases
- **Tools:** Git, Docker, Linux, GitHub Actions, Vercel, Railway, Fly.io

## Education and credentials

- B.Tech CSE, VIT Bhopal: provisional degree awarded, final degree May 2027
- BS Data Science and Applications, IIT Madras (expected 2027): Diploma in Programming, Diploma in Data Science, two advanced certificates
- NPTEL Elite certificates (Machine Learning, Marketing Analytics), HackerRank SQL (Advanced), Coursera Supervised ML, AWS Educate badges
- MPOnline (Govt. of MP and TCS JV) AI/ML and software engineering internship, May to Jul 2026
- 950+ day GeeksforGeeks streak, 200+ LeetCode problems

## Coding streaks

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Jainparth22&hide_border=true&theme=default" alt="GitHub streak" height="170" />
</p>

<p align="center">
  <a href="https://leetcode.com/u/jain22parth/"><img src="https://leetcard.jacoblin.cool/jain22parth?theme=light&font=Karma&ext=heatmap" alt="LeetCode stats and heatmap" width="520" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/GeeksforGeeks-950%2B%20day%20streak-2F8D46?style=for-the-badge" alt="GeeksforGeeks 950+ day streak" />
</p>

## Contact

[parthjain0722@gmail.com](mailto:parthjain0722@gmail.com)  |  [LinkedIn](https://www.linkedin.com/in/jainparth22)  |  [Portfolio](https://porfoliosample-zeta.vercel.app/)

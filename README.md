# Indraneel Samanta

**AI, Machine Learning & Data Systems Engineer**  
B.Tech in Artificial Intelligence & Machine Learning (AIML) | Dwarkadas J. Sanghvi College of Engineering (DJSCE), Mumbai (2024 -- 2028)

[LinkedIn](https://linkedin.com/in/indraneel-samanta) | [Portfolio](https://indraneelsamanta.vercel.app/) | [GitHub](https://github.com/NotCatfish)

---

## $\color{#58a6ff}{\textsf{\textbf{Objective and Core Philosophy}}}$

> **"First make it exist, then make it right, then make it beautiful."**
>
> My engineering journey is driven by an insatiable curiosity for how complex systems behave under load, how causal relationships emerge from raw noise, and how mathematically grounded software can solve tangible bottlenecks. I build from first principles: converting abstract mathematical formulation into working prototypes first, validating feasibility empirically, and iterating relentlessly until every layer achieves structural elegance, memory frugality, and deterministic reliability.

---

## $\color{#58a6ff}{\textsf{\textbf{About Me}}}$

I am an engineering student and systems builder specializing in **causal machine learning, hybrid dense and sparse information retrieval (RAG), and high-throughput data pipelines**. I design and deploy low-latency microservices with strict guarantees on data consistency, memory bounds, and execution latency.

- $\color{#3fb950}{\textsf{\textbf{Specialization:}}}$ Dense and sparse hybrid retrieval, multi-tier semantic caching, causal feature engineering, and database query acceleration.
- $\color{#3fb950}{\textsf{\textbf{Academics:}}}$ B.Tech candidate in Artificial Intelligence & Machine Learning at Dwarkadas J. Sanghvi College of Engineering (DJSCE), Mumbai.
- $\color{#3fb950}{\textsf{\textbf{Languages:}}}$ English (Fluent), Japanese (Preparing for JLPT N1), Hindi (Fluent), Bengali (Native).

### $\color{#bc8cff}{\textsf{\textbf{Core Engineering Principles}}}$

- $\color{#3fb950}{\textsf{\textbf{Empirical Rigor:}}}$ Zero guesswork; every optimization, cache boundary, and decision threshold must be backed by benchmark logs.
- $\color{#3fb950}{\textsf{\textbf{Temporal Integrity:}}}$ Zero lookahead bias and strict causal ordering across historical datasets and real-time streaming replay.
- $\color{#3fb950}{\textsf{\textbf{Resource Frugality:}}}$ Algorithmic memory compression (numeric downcasting, chunked Map-Reduce, compiled BLAS operations) to maximize throughput per compute unit.

---

## $\color{#58a6ff}{\textsf{\textbf{Technical Arsenal}}}$

- $\color{#3fb950}{\textsf{\textbf{Programming Languages:}}}$ Python, C, C++ (OOP / Systems), SQL (PostgreSQL, SQLite), TypeScript
- $\color{#3fb950}{\textsf{\textbf{Machine Learning and Generative AI:}}}$ XGBoost, Scikit-Learn, Optuna, Dense BAAI/BGE-Small + Sparse BM25 RRF, MiniLM Cross-Encoder, FastEmbed (ONNX), Qdrant Vector DB, LLM API Orchestration (Gemini 2.5 Flash, Groq Llama 3.3, GPT-4o)
- $\color{#3fb950}{\textsf{\textbf{Data Engineering and Analytics:}}}$ ETL Pipelines, Algorithmic Downcasting, PostgreSQL Buffer Streaming (`COPY`), CTE Query Optimization, A/B Testing & Net Financial Utility Simulation, Pandas, NumPy, Plotly, Seaborn
- $\color{#3fb950}{\textsf{\textbf{MLOps, Cloud and Systems:}}}$ FastAPI (Async Microservices), Docker, Data Version Control (DVC), Automated GitHub Actions CI/CD & Serverless Cron, Pytest (TDD), Supabase (RLS), IndexedDB, Sentry Observability, Linux

---

## $\color{#58a6ff}{\textsf{\textbf{Featured Engineering Projects}}}$

### $\color{#bc8cff}{\textsf{\textbf{1. StudyML -- Academic Intelligence and Hybrid RAG Platform}}}$
*Stack: FastAPI, Qdrant, React 19, TypeScript, FastEmbed (ONNX), PostgreSQL*  
**Links:** [GitHub Repository](https://github.com/NotCatfish/StudyML) | [Live Platform](https://studyml-live.vercel.app/)

- $\color{#3fb950}{\textsf{\textbf{Hybrid Dense + Sparse RAG Engine:}}}$ Architected a 3-stage retrieval pipeline combining 384-dim `BAAI/bge-small-en-v1.5`, `Qdrant/bm25` Reciprocal Rank Fusion (RRF), and `MiniLM-L-6-v2` Cross-Encoder reranking, achieving **100.0% Hit Rate@5**, **100.0% Context Precision@5**, and **1.0000 MRR** across 192 exam queries (80--93 ms RRF p50).
- $\color{#3fb950}{\textsf{\textbf{Sub-Millisecond Multi-Tier Caching:}}}$ Slashed repeat query latency to **0.04 ms (L1)** and **1.10 ms (L2)** by layering a thread-safe SHA-256 TTLCache (10,000 keys) over a Qdrant `semantic_cache` (0.88 cosine threshold across 54 master guides), keeping FastEmbed ONNX warm RSS **<420 MB** on Render.
- $\color{#3fb950}{\textsf{\textbf{Client-Direct LLM Orchestration and WebCrypto Vault:}}}$ Engineered direct browser streaming (Gemini 2.5 Flash with dynamic thinking budget, Groq Llama 3.3 70B, GPT-4o) secured by a client-side WebCrypto **AES-GCM-256** vault (600,000 PBKDF2 iterations) and offline IndexedDB hybrid search (22/22 tests passing).
- $\color{#3fb950}{\textsf{\textbf{AST ETL and Knowledge Graph Ingestion:}}}$ Built a Markdown AST ingestion pipeline transforming **924.38 MB (1,249 files, 672,890 words)** into deterministic chunks (380--480 tokens), indexing **8,030 vectors in Qdrant** and populating **7,285 PYQs across 67 subjects** in Supabase PostgreSQL.

---

### $\color{#bc8cff}{\textsf{\textbf{2. SpotiML -- Spotify Analytics and Causal Machine Learning Pipeline}}}$
*Stack: Python, XGBoost, Optuna, Docker, AWS, PostgreSQL, DVC, GitHub Actions*  
**Link:** [GitHub Repository](https://github.com/NotCatfish/Spotify-Analytics-Pipeline)

- $\color{#3fb950}{\textsf{\textbf{Causal Skip-Prediction and Target Encoding:}}}$ Engineered a 19-feature causal ML pipeline achieving **0.858 ROC-AUC** and **>=80.0% precision SLA** across 126,800 chronological streams, eliminating temporal leakage via expanding `cumsum/cumcount` Laplace target encoding (`weight=20`).
- $\color{#3fb950}{\textsf{\textbf{Memory Optimization and Matrix Acceleration:}}}$ Reduced dataset memory by **84.7% (277 MB to 42.5 MB)** using algorithmic numeric downcasting, accelerated 340+ genre aggregations by **>316x (<0.05s)** via compiled BLAS dot products, and cut temporal Map-Reduce RAM by **9,157x (1.6 GB to 0.18 MB)**.
- $\color{#3fb950}{\textsf{\textbf{Net Financial Utility A/B Testing Simulator:}}}$ Formulated an asymmetric error cost model (\$0.08/GB CDN bandwidth vs \$0.05/FP user disruption), demonstrating a calibrated **0.9234 threshold** saves **838 MB of CDN pre-fetch bandwidth** at **79.5% precision** without listener disruption.
- $\color{#3fb950}{\textsf{\textbf{Serverless Shadow Replay and High-Speed Ingestion:}}}$ Automated 24/7 serverless shadow evaluation via GitHub Actions cron (`14,47 * * * *`), causally replaying 1,385 live API listens with zero lookahead bias and speeding up bulk exports **281x (15 min to 3.20s)** via PostgreSQL buffer streaming.
- $\color{#3fb950}{\textsf{\textbf{Real-Time Microservice and Automated MLOps:}}}$ Deployed a Dockerized 7-endpoint FastAPI microservice delivering **3.48 ms median (4.49 ms P95) CPU inference latency**, backed by 24/24 passing Pytests, automated GitHub Actions CI/CD, and DVC artifact versioning.

---

### $\color{#bc8cff}{\textsf{\textbf{3. Otakufy -- Full-Stack Japanese Learning Platform and Relational Data Engine}}}$
*Stack: Next.js 16, React 19, PostgreSQL (Supabase RLS), Kuroshiro, Kuromoji, IndexedDB*  
**Links:** [GitHub Repository](https://github.com/NotCatfish/Otakufy) | [Live Platform](https://otakufy.vercel.app/)

- $\color{#3fb950}{\textsf{\textbf{Automated ETL and Solvability Parity:}}}$ Built an automated JSON-to-PostgreSQL ETL and reconciliation pipeline auditing 14,249 raw records down to 14,082 master rows (**15,261 playable cards**), repairing 1,500+ data defects to guarantee **100.0% solvability parity** with 0 SQL/JSON mismatches.
- $\color{#3fb950}{\textsf{\textbf{Database Query Optimization (74.6x Speedup):}}}$ Accelerated random quiz query execution by **74.6x** across 14,082 curriculum records by replacing multi-second SQL `ORDER BY random()` full-table scans with **indexed CTE slice queries** (`get_random_deck`).
- $\color{#3fb950}{\textsf{\textbf{Morphological Japanese NLP Pipeline:}}}$ Integrated a Japanese morphological NLP pipeline using Kuroshiro and **12 Kuromoji MeCab/IPADIC dictionaries (~18.8 MB)** with furigana hint masking during testing and two-tier Supabase caching.
- $\color{#3fb950}{\textsf{\textbf{Adaptive Spaced Repetition (SRS) Engine:}}}$ Engineered a stateful SRS mastery state machine backed by **LocalForage IndexedDB (v14)** cache invalidation, sessionStorage crash recovery checkpoints, and 16 RLS-secured PostgreSQL tables.

---

### $\color{#bc8cff}{\textsf{\textbf{4. Interactive Bilingual Portfolio}}}$
*Stack: React 19, Vite 8, Tailwind CSS v4, Framer Motion*  
**Link:** [Live Portfolio](https://indraneelsamanta.vercel.app/)

- $\color{#3fb950}{\textsf{\textbf{Frontend Architecture and Speed:}}}$ Built with React 19, Vite 8, and Tailwind CSS v4, compiling 2,186 modules in **1.62s** into **122.7 kB** total gzipped bundle size.
- $\color{#3fb950}{\textsf{\textbf{Bilingual Localization:}}}$ Synchronized 49-key English and Japanese i18n localization with hash-routed state and source-compiled PDF resumes.
- $\color{#3fb950}{\textsf{\textbf{Static Verification:}}}$ Scanned across 91 rules with **0 oxlint errors** alongside Vercel Analytics telemetry.

---

## $\color{#58a6ff}{\textsf{\textbf{Connect}}}$

- **LinkedIn:** [linkedin.com/in/indraneel-samanta](https://linkedin.com/in/indraneel-samanta)
- **Portfolio:** [indraneelsamanta.vercel.app](https://indraneelsamanta.vercel.app/)
- **GitHub:** [github.com/NotCatfish](https://github.com/NotCatfish)

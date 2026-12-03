<h1 align="center">Sajal Kanwal</h1>

<p align="center">
  <strong>Software Engineering · Systems Integration · Applied Machine Learning</strong>
</p>

<p align="center">
  I build the path from data and models to APIs, background workers, and usable applications.
</p>

<p align="center">
  <a href="https://sajal-kanwal.vercel.app/">Portfolio</a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/sajal-kanwal/">LinkedIn</a> &nbsp; / &nbsp;
  <a href="mailto:sajal.kanwal02@gmail.com">Email</a> &nbsp; / &nbsp;
  <a href="https://github.com/Sajal-kanwal/resume/blob/main/SajalML.pdf">Resume</a>
</p>

---

I'm a **B.Tech CSE student at Lovely Professional University**, specializing in Data Science & Machine Learning, graduating in **2027**. My work spans Python, TypeScript, SQL, and the engineering needed to connect them: data preparation, model evaluation, database design, asynchronous processing, and application interfaces.

I enjoy working through the questions behind a feature: **What happens when a job fails? How do we handle a repeated request? What evidence supports a model's prediction?**

**Open to internships and graduate opportunities in software development, systems engineering, and ML engineering.** Based in India.

### Explore my work

| Area | Start here |
| :--- | :--- |
| **Systems & backend engineering** | [LedgerCore](https://github.com/Sajal-kanwal/Solidius) — ledger correctness and workers · [Monocle](https://github.com/Sajal-kanwal/monocle) — queues and service integration |
| **Hands-on machine learning** | [Flux](https://github.com/Sajal-kanwal/flux) — model architecture and evaluation · [DigitLens](https://github.com/Sajal-kanwal/digit-lens) — CNN operations in NumPy |
| **Software & data applications** | [Nexus](https://github.com/Sajal-kanwal/nexus) — analytics, APIs, and decision support · [RecoveryOS](https://github.com/Sajal-kanwal/recovery-os) — ML with explicit execution policies |

## Selected projects

### [Monocle](https://github.com/Sajal-kanwal/monocle) · Codebase search & Q&A

Connect a GitHub repository, search its source code, and ask questions with file references.

- Direct source-code embeddings in PostgreSQL/pgvector, with repository context assembled for streamed Gemini responses.
- BullMQ/Redis ingestion workers with deterministic indexing job IDs, retry backoff, and progress tracking; typed APIs with tRPC and Clerk authentication.

**TypeScript · Next.js · PostgreSQL · Redis · BullMQ · Gemini**  
[Ingestion code](https://github.com/Sajal-kanwal/monocle/blob/main/src/lib/github-loader.ts) · [Queue & worker implementation](https://github.com/Sajal-kanwal/monocle/blob/main/src/lib/queue.ts)

### [Nexus](https://github.com/Sajal-kanwal/nexus) · Supply-chain decision support

An integrated prototype for exploring inventory, demand forecasts, and replenishment scenarios.

- Connects Python batch analytics, a PostgreSQL dimensional model, NestJS APIs, and a React dashboard.
- Implements a what-if simulator for safety stock, reorder points, supplier minimum order quantities, and changing service-level targets.

**Python · NestJS · React · PostgreSQL · Prisma · Docker**  
[Replenishment service](https://github.com/Sajal-kanwal/nexus/blob/main/backend/src/replenishment/replenishment.service.ts) · [Service tests](https://github.com/Sajal-kanwal/nexus/blob/main/backend/src/replenishment/replenishment.service.spec.ts)  
<sub>Uses transformed public data with synthetic augmentation.</sub>

### [Flux](https://github.com/Sajal-kanwal/flux) · Deep learning for limit-order-book data

A custom PyTorch model for joint price-direction classification and return regression.

- Combines variable selection, LSTM encoding, multi-head attention, and gated residual layers; includes DeepLOB baselines and a configurable ablation runner.
- Covers feature engineering, temporal dataset splits, macro-F1/MCC evaluation, dynamic INT8 inference, and a FastAPI serving layer.

**Python · PyTorch · NumPy · scikit-learn · FastAPI · TensorBoard**  
[Model implementation](https://github.com/Sajal-kanwal/flux/blob/main/src/models/lob_transformer.py) · [Experiments](https://github.com/Sajal-kanwal/flux/blob/main/scripts/run_ablation.py) · [Recorded results](https://github.com/Sajal-kanwal/flux/blob/main/results/power_train_results.json)  
<sub>The checked-in training results use synthetic data.</sub>

### [LedgerCore](https://github.com/Sajal-kanwal/Solidius) · Financial ledger & wallet backend

A backend project focused on transaction integrity and recoverable processing.

- Implements balanced double-entry postings, integer monetary amounts, ordered account locking, and request-fingerprint checks for idempotency keys.
- Includes an outbox worker, scheduled reconciliation checks, and tests for posting invariants and API workflows.

**TypeScript · NestJS · PostgreSQL · Prisma · Jest**  
[Posting engine](https://github.com/Sajal-kanwal/Solidius/blob/main/src/modules/ledger/services/posting.service.ts) · [Reconciliation worker](https://github.com/Sajal-kanwal/Solidius/blob/main/src/workers/reconciliation.worker.ts) · [Tests](https://github.com/Sajal-kanwal/Solidius/tree/main/test)

## More engineering work

| Project | Implementation focus |
| :--- | :--- |
| **[RecoveryOS](https://github.com/Sajal-kanwal/recovery-os)** | Payment-recovery prototype: calibrated XGBoost, expected-value action selection, deterministic policies, webhook handling, and failure-path tests. Synthetic-data evaluation and Razorpay test-mode integration. |
| **[Loom](https://github.com/Sajal-kanwal/loom)** | SEC-filing research: dense + keyword retrieval with reciprocal rank fusion, typed agent tools, citation validation, and tests for unsupported claims and judge failures. |
| **[DigitLens](https://github.com/Sajal-kanwal/digit-lens)** | Implements convolution, pooling, and a CNN forward pass in NumPy, then compares outputs with a Keras-trained model. A focused study of what happens inside the network. |
| **[Vendor Performance Analysis](https://github.com/Sajal-kanwal/Vendor-Performance-Analysis)** | Python/MySQL batch ingestion, CTE-based vendor analytics, data-quality checks, feature engineering, and pytest coverage. |
| **[Airbnb ELT](https://github.com/Sajal-kanwal/airbnb-snowflake-dbt)** | Snowflake/dbt transformations across bronze, silver, and gold layers, with incremental models and snapshot configuration. |
| **[SQL Data Warehouse](https://github.com/Sajal-kanwal/sql-data-warehouse-analytics-project)** | CRM/ERP ingestion, T-SQL cleansing procedures, dimensional views, and customer/product analytical queries. |

## Tools I use

| Work | Tools |
| :--- | :--- |
| **Programming** | Python, TypeScript, JavaScript, SQL |
| **Backend & integration** | FastAPI, NestJS, Node.js, REST, tRPC, Redis, BullMQ |
| **ML & evaluation** | PyTorch, scikit-learn, XGBoost, Keras, pandas, NumPy, statsmodels |
| **Data & retrieval** | PostgreSQL, MySQL, SQL Server, pgvector, Prisma, SQLAlchemy, dbt, Snowflake |
| **Interfaces & development** | React, Next.js, Docker, Linux/Bash, Git, pytest, Jest |

<details>
<summary><strong>Education, certifications & community</strong></summary>

- **B.Tech CSE (Data Science & ML)** — Lovely Professional University, 2023–2027 · CGPA **8.7/10**.
- **Oracle certifications:** Agentic AI Certified Foundations Associate; OCI 2025 Generative AI Professional; OCI 2025 AI Foundations Associate.
</details>

---

<p align="center">
  Interested in the implementation? Start with a project above.<br>
  For opportunities or collaboration: <a href="mailto:sajal.kanwal02@gmail.com">sajal.kanwal02@gmail.com</a>
</p>

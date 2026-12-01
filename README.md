# Scott Koskoski

**Analytics Engineering · Data Science · Machine Learning · Software Engineering**
Memphis, TN · [LinkedIn](https://linkedin.com/in/scott-koskoski) · [Email](mailto:scottkoskoski@gmail.com)
*M.S. Computer Science, University of Tennessee (May 2026, GPA 3.97) · M.A. Economics, University of Memphis*

---

## About

I'm a senior analytics engineer who works across data science, machine learning and software engineering, with seven years in logistics, retail and finance. My strength is applying economics to pricing and cost decisions: I build the model or tool, and I frame it around the business decision it has to inform.

Recent work at Green Mountain Technology:

- **Cost Efficiency Index** — a freight-cost market benchmark. A model predicts each shipment's cost from shipment traits alone, excluding customer and carrier by design, so actual ÷ predicted shows how far above or below market a customer pays. A Fortune 10 customer's vice president used it to gauge leverage in carrier negotiations.
- **Site-selection optimizer** — picks the best network of distribution centers from real shipment history and proves each answer optimal, using Lagrangian bounds and exact integer programming.
- **Deployment tooling** — a tested Python tool that provisions each customer's Microsoft Fabric and Power BI environment from one configuration entry, replacing a 14-step manual setup.
- **Anomaly detection and LLM pipelines** — per-customer anomaly detection with a controlled evaluation design, and an LLM pipeline that documents cost-allocation rules from production databases.

---

## Featured Projects

| Project | What it does |
|---|---|
| **[Stream Sentinel](https://github.com/scottkoskoski/stream-sentinel)** | Real-time fraud detection on Apache Kafka and Redis. Optuna-tuned XGBoost trained on 590,000+ real IEEE-CIS transactions (0.97 AUC on a stratified validation split). Per-message scoring cut from ~30 ms to 0.32 ms with C++ inference and a vectorized feature path. Hot-swappable model registry, live A/B testing via two-proportion z-tests, and PSI drift alerts that queue retraining. |
| **[Civic Pulse](https://github.com/scottkoskoski/civic-pulse)** | dbt project on public Memphis crime data ingested from the city's open-data API. Staging-to-marts star schema with surrogate keys, generic and singular tests, a Jinja macro, an incremental fact model, and an SCD Type 2 snapshot. |
| **[spottedowl.ai](https://spottedowl.ai)** | AI career platform that interviews candidates and turns their career story into a structured profile, tailored resumes and matches for hiring teams. As founding engineer (part-time, frontend-focused) on a two-person team, I defined and shipped candidate onboarding and the dashboard in Next.js, React and TypeScript, directing an AI coding agent through reviewed plans, tests and code review. Private repositories. |
| **[DDoS Detection (PySpark)](https://github.com/scottkoskoski/ddos-pyspark)** | PySpark MLlib pipeline over 225,000+ network flows from the Canadian Institute for Cybersecurity. Compares logistic regression, random forest, and gradient-boosted trees; the grid-searched random forest reaches 99.9% recall and 99.99% precision on held-out data. Containerized Jupyter environment for reproducibility. |
| **[RISC-V RV32IM Emulator](https://github.com/scottkoskoski/isa-project)** | 32-bit RISC-V processor emulator in C with a classical five-stage pipeline. Full RV32I and RV32M instruction support, six-format decoder, ELF loader, 1 MiB little-endian memory with bounds checking. |

Also private: **RAG-Lab**, a retrieval-augmented generation system over nearly 150,000 Bureau of Labor Statistics wage records (FAISS, BGE embeddings, FastAPI). Proprietary work and private repos can be discussed in interviews.

---

## Core Stack

**Languages** — Python, SQL (T-SQL), R (package development, Shiny), C/C++, TypeScript (React)

**Machine Learning** — XGBoost, LightGBM, CatBoost, scikit-learn, Spark MLlib, Optuna, PyTorch, TensorFlow

**Statistics & Optimization** — A/B testing, causal modeling, forecasting (ARIMA, GAM), anomaly detection, integer programming

**LLMs & Retrieval** — RAG, FAISS, BGE embeddings, Hugging Face, LLM output evaluation

**Analytics Engineering** — dbt, Microsoft Fabric, Power BI (semantic models, deployment pipelines), Tableau, SQL Server, PostgreSQL, PySpark, pandas

**Software Engineering** — FastAPI, Flask, Apache Kafka, Redis, Docker, Git, GitHub Actions, GitLab, Azure

---

## Experience

**Senior Analytics Engineer** — Green Mountain Technology (Nov 2025 – Present)
*Previously: Senior Solutions Engineer (Apr–Oct 2025), Solutions Engineer II (Oct 2022 – Mar 2025), Solutions Engineer I (Aug 2020 – Apr 2022)*

**Data Analyst** — AutoZone (May 2022 – Oct 2022)

**Analytics Associate, Merchant Analytics** — Argus Information & Advisory Services, a Verisk business, now TransUnion (Jun 2019 – Jul 2020)

Full work history and project detail on my [resume](./ScottKoskoski.pdf).

---

*Last updated: December 2026*

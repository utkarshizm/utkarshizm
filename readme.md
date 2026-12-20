```text
$ ./status_check.sh --engineer=utkarsh_pandey

Alongside               live       18/18 top-1     synthetic eval   OK
DocSoft (RAG API)        live       p95 2.16s       eval 6/6         OK
NYC Taxi ETL Pipeline    scheduled  3.5M+ rec/mo    anomaly caught   OK
Olist Revenue Analysis   shipped    94,398 cust     ~900% ROI model  OK
Salesforce Agentforce    innovator  84 badges       4 superbadges    OK

$ echo $STATUS
open to AI / GenAI / Data Engineering internships
```

# Utkarsh Pandey

AI engineer specializing in retrieval-augmented generation, semantic recommendation systems and applied data engineering, finishing a B.Tech in Electronics & Communication Engineering at JSS Academy of Technical Education (2023–2027).

Most of my work comes down to three problems. Getting language models to give correct, sourced answers, building recommendation systems that understand what users actually need, and making sure the data feeding these systems doesn't quietly break at scale.

I build, deploy and evaluate my projects, including documenting where they fail and what I changed to improve them.

[Portfolio](https://utkarshizm.github.io/Portfolio/) / [LinkedIn](https://www.linkedin.com/in/utkarsh-pandey-076286298) / [Trailhead](https://www.salesforce.com/trailblazer/utcarssh) / [pandeyutkarsh060@gmail.com](mailto:pandeyutkarsh060@gmail.com)

---

## Work

### 01. Alongside (2026)

*An AI-powered local assistance marketplace combining multilingual conversational booking, semantic recommendations and operational analytics.*

[Interactive Demo](https://alongside.utkarshizm.workers.dev/?demo=1) / [Live Website](https://alongside.utkarshizm.workers.dev/) / [Source](https://github.com/utkarshizm/alongside) / [Evaluation](https://github.com/utkarshizm/alongside#evaluation)

Suppose someone needs help comparing gaming laptops. Three available companions meet the location and service requirements, but the most experienced one specializes in phones. A conventional scoring system ranks that person first.

I built a hybrid recommendation engine combining BGE-M3 multilingual embeddings, cosine similarity and deterministic eligibility filters to account for the actual task. The ranking combines 60% semantic similarity and 40% profile criteria, with an explanation of each recommendation.

Evaluated against 18 synthetic English and Hindi requests using live Cloudflare Workers AI inference.

| Metric | Rule-based | Hybrid AI |
|---|---:|---:|
| Top-1 Accuracy | 33.33% | **100%** |
| Mean Reciprocal Rank | 0.6111 | **1.0000** |
| NDCG@3 | 0.7103 | **1.0000** |
| Recall@3 | 1.0000 | 1.0000 |

I also built a conversational booking assistant using Llama 3.3 70B that converts English, Hindi and Hinglish requests into structured booking details.

The initial evaluation exposed a service classification failure. The model assigned the same service tier to every scenario. After revising the prompt and introducing deterministic intent resolution, exact matches improved from **0/12 to 12/12** across the synthetic regression suite.

The application includes GitHub OAuth, signed sessions, role-based access control, AI usage limits, booking lifecycle management, messaging, reviews and an operations analytics dashboard.

Deployed on Cloudflare Workers with D1 and GitHub Actions CI/CD. The public guest demo lets visitors explore recorded AI recommendations, simulate bookings and inspect analytics without signing in.

*Evaluation results are based on small synthetic datasets. Real-world recommendation quality requires further validation.*

`TypeScript` `React` `Llama 3.3` `BGE-M3` `Embeddings` `Cosine Similarity` `Cloudflare Workers AI` `D1` `SQL` `GitHub Actions`

---

### 02. DocSoft (2026)

*A multi-tenant retrieval-augmented generation API built with FastAPI, LangChain and Pinecone.*

Built a document question-answering system that retrieves relevant passages, generates grounded responses and returns source references.

Deployed with Docker and CI/CD through GitHub Actions. Load-tested to **1.48s p50 / 2.16s p95** under concurrent traffic, where I also found and documented an unhandled rate-limit failure that converted an upstream HTTP 429 into a 500 error at five simultaneous users.

A deterministic evaluation harness confirmed the system resolved **6 of 6 test facts correctly** with retrieval, against 0 of 6 for the base model without retrieval. It also declined to answer when the supplied context didn't support an answer.

`Python` `FastAPI` `LangChain` `Pinecone` `RAG` `Vector Database` `Docker` `GitHub Actions`

[Live API](https://docsoft-tueu.onrender.com/docs) / [Source](https://github.com/utkarshizm/DocSoft)

---

### 03. NYC Taxi ETL Pipeline (2026)

*A Bronze-Silver-Gold data pipeline on Azure Databricks, processing 3.5M+ trip records a month.*

While validating the output, I caught a single corrupted fare of **$863,000 for a 1.6-mile trip** that was skewing monthly revenue estimates by roughly 5x.

I added a validation filter to prevent similar anomalies from passing through silently and verified identical output across repeated runs on 2.8M+ rows.

The pipeline runs on a scheduled Databricks Workflow with a dedicated validation and failure-alert step.

`Python` `PySpark` `Azure Databricks` `Delta Lake` `Unity Catalog` `ETL` `Data Validation`

[Source](https://github.com/utkarshizm/nyc-taxi-etl-pipeline)

---

### 04. Olist Revenue & Retention (2026)

*An end-to-end customer retention and revenue analysis covering 94,398 customers and R$15.6M in revenue.*

Built a SQL analysis workflow connected to an interactive Streamlit dashboard to investigate customer behaviour, revenue concentration and retention opportunities.

Identified a **23,082-customer segment responsible for 39.6% of total revenue** while showing early churn signals. Modeled a targeted reactivation campaign with a projected ROI of approximately 900%.

`SQL` `Python` `Pandas` `Streamlit` `Customer Segmentation` `Business Analytics`

[Source](https://github.com/utkarshizm/olist-revenue-retention)

---

### 05. Zomato Market Analysis (2026)

*A geographic and competitive analysis of 51,717+ Bangalore restaurant listings, modeled in Power BI.*

Used DAX measures and geographic heat maps to investigate pricing, restaurant density, customer ratings and market competition.

Identified an underserved segment with an average cost of ₹463 and a rating of 3.7 stars in the BTM Layout and HSR corridor, then developed a cloud-kitchen market entry strategy around it.

`Python` `Power BI` `DAX` `Data Visualization` `Market Analysis`

[Live Dashboard](https://utkrsh.lovable.app/projects/zomato)

---

## Engineering & Evaluation

I try to measure how my systems perform, understand their failure modes and document the results.

| Project | Evaluation | Result |
|---|---|---|
| Alongside | Semantic ranking | 18/18 synthetic first-choice matches |
| Alongside | Structured booking extraction | 12/12 synthetic regression cases |
| Alongside | Ranking latency | 1.082s p50 / 3.872s p95 in local evaluation |
| DocSoft | Grounded retrieval evaluation | 6/6 facts vs 0/6 without retrieval |
| DocSoft | Concurrent load testing | 1.48s p50 / 2.16s p95 |
| NYC Taxi ETL | Pipeline throughput | 3.5M+ records/month |
| NYC Taxi ETL | Repeated-run consistency | Identical output on 2.8M+ rows |
| Olist | Customer analysis | 94,398 customers |

---

## Technical Stack

| Domain | Technologies |
|---|---|
| Programming | Python, SQL, TypeScript, JavaScript |
| Generative AI | LLMs, RAG, Prompt Engineering, Structured Outputs, LLM Evaluation |
| Models & Frameworks | Llama 3.3, BGE-M3, LangChain, OpenAI API, Gemini API, Workers AI |
| Retrieval & Recommendations | Embeddings, Semantic Search, Cosine Similarity, Hybrid Ranking, Pinecone |
| Machine Learning | Scikit-learn, Pandas, NumPy, Feature Engineering, EDA |
| Data Engineering | PySpark, Azure Databricks, Delta Lake, Unity Catalog, ETL Pipelines |
| Backend & APIs | FastAPI, REST APIs, Cloudflare Workers, OAuth |
| Frontend | React, Vite, Tailwind CSS, Streamlit |
| Databases | SQL, Cloudflare D1, SQLite, Vector Databases |
| Cloud & DevOps | Microsoft Azure, Cloudflare, Docker, Git, GitHub Actions, CI/CD |
| Analytics & BI | Power BI, Tableau, DAX, Matplotlib, Seaborn, Plotly |
| Salesforce | Agentforce, Apex, Prompt Builder, Data Cloud |

---

## Salesforce Agentforce

**Agentblazer Champion & Innovator — 2026**

84 badges and four superbadges completed.

- Apex for Agentforce
- Prompt Builder Templates
- Data Stream Fundamentals
- Apex Callouts

[View Trailhead Profile](https://www.salesforce.com/trailblazer/utcarssh)

---

## Certifications & Professional Learning

- Google AI Professional Certificate — Google
- Azure AI Essentials — Microsoft
- SQL (Advanced) — HackerRank
- GenAI 360 — Activeloop
- GitHub Professional Certificate
- Career Essentials in Data Analysis — Microsoft

### Industry Job Simulations

- JPMorgan Chase — Forage
- Tata Group — Forage
- Deloitte Australia — Forage

---

## Currently Exploring

- Autonomous AI agents and tool calling
- Advanced retrieval-augmented generation
- Multilingual recommendation systems
- LLM evaluation and observability
- Production inference optimization
- Scalable data engineering architectures

---

## Education

**JSS Academy of Technical Education**

Bachelor of Technology in Electronics & Communication Engineering

2023–2027 · Final Year

---

## Let's Connect

Open to internship and entry-level opportunities in Generative AI, AI Engineering, Machine Learning, Data Engineering and Data Analytics.

[Portfolio](https://utkarshizm.github.io/Portfolio/) / [LinkedIn](https://www.linkedin.com/in/utkarsh-pandey-076286298) / [GitHub](https://github.com/utkarshizm) / [Email](mailto:pandeyutkarsh060@gmail.com)

```text
$ whoami
Utkarsh Pandey

$ cat current_focus.txt
Building AI systems, evaluating their performance
and engineering the data pipelines behind them.

$ echo $AVAILABILITY
Open to opportunities
```

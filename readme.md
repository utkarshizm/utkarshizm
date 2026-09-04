# Utkarsh Pandey
**AI Engineer & Data Scientist** — building production AI systems and the data infrastructure underneath them

Final-year Electronics & Communication Engineering student specializing in GenAI/LLM engineering, backed by hands-on data engineering and analytics work. I don't just prototype with LLMs — I deploy, evaluate, and scale them.

🎓 B.Tech, Electronics & Communication Engineering — JSS Academy of Technical Education, Noida · 2023–2027
🧠 Core: Generative AI · Data Engineering · Data Science · Business Intelligence
🌱 Currently building: AI agents, advanced RAG systems, and production LLM applications
🎯 Seeking: Data Science, AI, GenAI, or Data Engineering internships
⚡ Leading a 100+ member technical community at OdNest, JSS Academy

📍 India · 🌐 [Portfolio](https://utkarshizm.github.io/Portfolio/) · 💼 [LinkedIn](https://www.linkedin.com/in/utkarsh-pandey-076286298) · 🏆 [Salesforce Trailblazer Profile](https://www.salesforce.com/trailblazer/utcarssh)

---

## Skills

**AI & Machine Learning**
Python · Scikit-learn · Pandas · NumPy

**Generative AI**
LangChain · RAG · Vector Databases (Pinecone) · AI Agents · Prompt Engineering · Google Gemini API · OpenAI API

**Data Engineering**
PySpark · Spark SQL · Databricks · Delta Lake · SQL · Azure

**BI & Analytics**
Power BI · Tableau · DAX · Streamlit · Plotly · Statistics · EDA

**Enterprise AI Platforms**
Salesforce Agentforce · Apex · Prompt Builder · Data 360

---

## Featured Projects

### 🚕 NYC Taxi ETL Pipeline
**PySpark · Databricks · Delta Lake · Azure**

A scalable Bronze → Silver → Gold ETL pipeline processing real-world NYC TLC taxi trip data on Azure Databricks.

```
NYC TLC DATA
     │
     ▼
┌─────────────┐
│   BRONZE    │  Raw data
└──────┬──────┘
       ▼
┌─────────────┐
│   SILVER    │  Cleaned + validated
└──────┬──────┘
       ▼
┌─────────────┐
│    GOLD     │  Analytics-ready
└──────┬──────┘
       ▼
 ANALYTICS-READY DATA
```

**Highlights**
- 3.5M+ records/month processed
- Bronze → Silver → Gold architecture with a scheduled, dependency-linked Databricks Workflow (ETL → validation → failure alert)
- Caught and fixed a live data-quality bug: a corrupted $863K fare on a 1.6-mile trip was skewing revenue aggregates ~5×; added an explicit validation filter to catch it going forward
- `percentile_approx` used for sub-linear-cost duration metrics at scale
- Verified deterministic output across 3 consecutive runs on 2.8M+ rows
- Zero-maintenance, self-updating date logic
- Redeployed on Azure Databricks as managed Delta Lake tables under Unity Catalog

**Stack:** PySpark · Python · Databricks · Delta Lake · Unity Catalog

[View Blueprints →](https://github.com/utkarshizm/nyc-taxi-etl-pipeline)

---

### 🧠 DocSoft — Multi-Tenant RAG API
**RAG · LangChain · FastAPI · Pinecone**

A production-grade Retrieval-Augmented Generation system for natural-language Q&A across enterprise documents — every answer traced back to its source.

```
 DOCUMENTS
     │
     ▼
 SEMANTIC CHUNKING
     │
     ▼
 VECTOR SEARCH
     │
     ▼
 CROSS-ENCODER RERANKING
     │
     ▼
    LLM
     │
     ▼
 CITATION-VERIFIED ANSWER
```

**Highlights**
- Multi-tenant data isolation enforced via namespace-scoped API keys
- Async threadpool offloading, zero-touch CI/CD via GitHub Actions (→ Render)
- Load-tested under concurrent traffic: 1.48s p50 / 2.16s p95 latency; identified an unhandled 429→500 rate-limit failure at 5 concurrent users
- Deterministic evaluation harness: RAG-grounded responses resolved 6/6 facts the base LLM couldn't answer alone (0/6), correctly declining when context was insufficient

**Stack:** FastAPI · Docker · LangChain · Pinecone · Gemini API · GitHub Actions

[Live Demo →](https://docsoft-tueu.onrender.com/docs) · [Source →](https://github.com/utkarshizm/DocSoft)

---

### 💰 Olist — Revenue & Retention Analysis
**SQL · Streamlit**

An end-to-end analytics system investigating customer behavior, revenue concentration, and retention risk.

```
94,398 CUSTOMERS
      │
      ▼
     SQL
      │
      ▼
 SEGMENTATION
      │
      ▼
 REVENUE ANALYSIS
      │
      ▼
 RETENTION RISK
      │
      ▼
 ACTION STRATEGY
```

**Highlights**
- 94,398 customers analyzed across R$15.6M in revenue
- Cohort retention, LTV decile concentration, and RFM segmentation
- Identified a 23,082-customer at-risk segment (39.6% of revenue)
- Modeled a reactivation campaign projecting ~900% ROI

**Stack:** SQL · Python · Streamlit

[View Analysis →](https://github.com/utkarshizm/olist-revenue-retention)

---

### 🍽️ Zomato Restaurant Market Analysis
**Python · Power BI · DAX**

Cleaned and analyzed Bangalore restaurant data to identify cloud-kitchen market opportunities.

```
51,717+ RECORDS
      │
      ▼
 DATA CLEANING
      │
      ▼
 FEATURE ENGINEERING
      │
      ▼
 DAX MODEL
      │
      ▼
 POWER BI DASHBOARD
      │
      ▼
 MARKET INTELLIGENCE
```

**Highlights**
- 51,717+ records cleaned and processed with Pandas
- Interactive Power BI dashboard with custom DAX measures and cross-chart filtering
- Geographic heat maps identified a high-opportunity segment (₹463 avg cost, 3.7★) in the BTM Layout/HSR corridor
- Delivered a data-backed cloud-kitchen entry strategy with cuisine gap analysis

**Stack:** Python · Pandas · Power BI · DAX

[Explore Dashboard →](https://utkrsh.lovable.app/projects/zomato)

---

## Salesforce Agentforce — Enterprise AI Platform

Extending agent-building skills beyond my own stack to Salesforce's enterprise AI platform.

**🏆 Agentblazer Champion & Innovator (2026)** · 84 badges · 36,575+ points

**Superbadges completed:**
- **Apex for Agentforce** — implemented custom Apex agent actions
- **Prompt Builder Templates** — built AI-grounding prompt templates for agent workflows
- **Data Stream Fundamentals** — connected and streamed Salesforce data into Data 360
- **Apex Callouts** — developed Apex REST/SOAP callouts to external systems

[View full Trailhead profile →](https://www.salesforce.com/trailblazer/utcarssh)

---

## Certifications

- 🧠 Google AI Professional Certificate — Google · Coursera
- ☁️ Azure AI Essentials Professional Certificate — Microsoft · LinkedIn
- 🗄️ SQL (Advanced) Skill Certification — HackerRank
- 🤖 GenAI 360: Generative AI Fundamentals — Activeloop
- 🐙 GitHub Professional Certificate — GitHub
- 📊 Career Essentials in Data Analysis — Microsoft · LinkedIn
- 🏦 Quantitative Research Job Simulation — JPMorgan Chase · Forage
- 🤖 GenAI-Powered Data Analytics Simulation — Tata Group · Forage
- 📈 Data Analytics Job Simulation — Deloitte Australia · Forage

---

## Currently

- ✅ Data Science · Machine Learning · Generative AI · RAG Applications
- ✅ Data Engineering · PySpark · Azure Databricks · Delta Lake
- ✅ Business Intelligence · Salesforce Agentforce
- 🔄 Deepening: AI Agents · Advanced RAG · Production LLM Applications · Scalable Data Systems

---

📫 Reach me at **pandeyutkarsh060@gmail.com** — let's build something.

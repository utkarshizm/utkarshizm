<div align="center">

# Utkarsh Pandey

### AI Engineer & Data Scientist — building production AI systems and the data infrastructure underneath them

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=2E86AB&center=true&vCenter=true&width=600&lines=Building+production+RAG+systems...;Deploying+AI+agents+on+Salesforce+Agentforce...;Scaling+ETL+pipelines+on+Databricks...;Final-Year+ECE+%40+JSS+Academy)](https://git.io/typing-svg)

[![Portfolio](https://img.shields.io/badge/Portfolio-utkarshizm.github.io-2E86AB?style=for-the-badge&logo=googlechrome&logoColor=white)](https://utkarshizm.github.io/Portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/utkarsh-pandey-076286298)
[![Salesforce Trailblazer](https://img.shields.io/badge/Trailblazer-Innovator%202026-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white)](https://www.salesforce.com/trailblazer/utcarssh)
[![Email](https://img.shields.io/badge/Email-Reach%20Out-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:pandeyutkarsh060@gmail.com)

</div>

---

## About

Final-year Electronics & Communication Engineering student specializing in **GenAI/LLM engineering**, backed by hands-on **data engineering** and **analytics** work. I don't just prototype with LLMs — I deploy, evaluate, and scale them.

```yaml
education:    "B.Tech, ECE — JSS Academy of Technical Education, Noida (2023–2027)"
focus:        ["Generative AI", "Data Engineering", "Data Science", "Business Intelligence"]
building_now: ["AI agents", "Advanced RAG systems", "Production LLM applications"]
seeking:      "Data Science / AI / GenAI / Data Engineering internships"
leading:      "100+ member technical community @ OdNest, JSS Academy"
location:     "India"
```

---

## Tech Stack

<div align="center">

**AI & Machine Learning**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)

**Generative AI**
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square&logo=pinecone&logoColor=white)

**Data Engineering**
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

**Deployment & Ops**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

**BI & Analytics**
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**Enterprise AI Platform**
![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![Agentforce](https://img.shields.io/badge/Agentforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white)

</div>

---

## Featured Projects

<details open>
<summary><b>🧠 DocSoft — Multi-Tenant RAG API</b></summary>
<br>

**Production-grade RAG microservice with citation-verified answers.**

```
DOCUMENTS → SEMANTIC CHUNKING → VECTOR SEARCH → CROSS-ENCODER RERANKING → LLM → CITATION-VERIFIED ANSWER
```

| Metric | Result |
|---|---|
| Latency (p50 / p95) | 1.48s / 2.16s under concurrent load |
| Grounding accuracy | 6/6 facts resolved (vs. 0/6 base LLM) |
| Tenant isolation | Namespace-scoped API keys |
| CI/CD | GitHub Actions → Render, zero-touch |
| Bug caught | Unhandled 429→500 rate-limit failure at 5 concurrent users |

**Stack:** `FastAPI` `Docker` `LangChain` `Pinecone` `Gemini API` `GitHub Actions`

[**Live Demo →**](https://docsoft-tueu.onrender.com/docs) &nbsp;|&nbsp; [**Source →**](https://github.com/utkarshizm/DocSoft)

</details>

<details>
<summary><b>🚕 NYC Taxi ETL Pipeline</b></summary>
<br>

**Bronze → Silver → Gold pipeline on Azure Databricks, 3.5M+ records/month.**

```
NYC TLC DATA → BRONZE (raw) → SILVER (cleaned/validated) → GOLD (analytics-ready)
```

| Metric | Result |
|---|---|
| Volume | 3.5M+ records/month |
| Anomaly caught | $863K fare on a 1.6-mile trip — skewed revenue ~5× before a validation filter caught it |
| Determinism | Verified identical output across 3 runs on 2.8M+ rows |
| Orchestration | Scheduled Databricks Workflow (ETL → validation → failure alert) |
| Scale optimization | `percentile_approx` for sub-linear-cost duration metrics |

**Stack:** `PySpark` `Python` `Databricks` `Delta Lake` `Unity Catalog`

[**Source →**](https://github.com/utkarshizm/nyc-taxi-etl-pipeline)

</details>

<details>
<summary><b>💰 Olist — Revenue & Retention Analysis</b></summary>
<br>

**SQL-to-Streamlit pipeline surfacing a 900% ROI retention play.**

```
94,398 CUSTOMERS → SQL → SEGMENTATION → REVENUE ANALYSIS → RETENTION RISK → ACTION STRATEGY
```

| Metric | Result |
|---|---|
| Customers analyzed | 94,398 |
| Revenue tracked | R$15.6M |
| At-risk segment | 23,082 customers (39.6% of revenue) |
| Projected ROI | ~900% from proposed reactivation campaign |

**Stack:** `SQL` `Python` `Streamlit`

[**Source →**](https://github.com/utkarshizm/olist-revenue-retention)

</details>

<details>
<summary><b>🍽️ Zomato Restaurant Market Analysis</b></summary>
<br>

**Power BI dashboard identifying a high-opportunity cloud-kitchen segment.**

```
51,717+ RECORDS → CLEANING → FEATURE ENGINEERING → DAX MODEL → DASHBOARD → MARKET INTELLIGENCE
```

| Metric | Result |
|---|---|
| Records cleaned | 51,717+ Bangalore restaurants |
| Opportunity found | ₹463 avg cost, 3.7★ segment in BTM Layout/HSR corridor |
| Deliverable | Data-backed cloud-kitchen entry strategy with cuisine gap analysis |

**Stack:** `Python` `Pandas` `Power BI` `DAX`

[**Live Dashboard →**](https://utkrsh.lovable.app/projects/zomato)

</details>

---

## Salesforce Agentforce — Enterprise AI Platform

<div align="center">

![Agentblazer](https://img.shields.io/badge/Agentblazer-Champion%20%26%20Innovator%202026-00A1E0?style=for-the-badge&logo=salesforce&logoColor=white)
![Badges](https://img.shields.io/badge/Badges-84-1798c1?style=flat-square)
![Points](https://img.shields.io/badge/Points-36%2C575%2B-1798c1?style=flat-square)
![Superbadges](https://img.shields.io/badge/Superbadges-4-1798c1?style=flat-square)

</div>

Extending agent-building skills beyond my own stack to Salesforce's enterprise AI platform.

| Superbadge | Skill Demonstrated |
|---|---|
| **Apex for Agentforce** | Custom Apex agent actions |
| **Prompt Builder Templates** | AI-grounding prompt templates for agent workflows |
| **Data Stream Fundamentals** | Streaming Salesforce data into Data 360 |
| **Apex Callouts** | REST/SOAP callouts to external systems |

[**View full Trailhead profile →**](https://www.salesforce.com/trailblazer/utcarssh)

---

## Certifications

<div align="center">

![Google](https://img.shields.io/badge/Google-AI_Professional_Certificate-4285F4?style=flat-square&logo=google&logoColor=white)
![Microsoft](https://img.shields.io/badge/Microsoft-Azure_AI_Essentials-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![HackerRank](https://img.shields.io/badge/HackerRank-SQL_Advanced-2EC866?style=flat-square&logo=hackerrank&logoColor=white)
![Activeloop](https://img.shields.io/badge/Activeloop-GenAI_360-6A0DAD?style=flat-square)
![GitHub](https://img.shields.io/badge/GitHub-Professional_Certificate-181717?style=flat-square&logo=github&logoColor=white)
![JPMorgan](https://img.shields.io/badge/JPMorgan_Chase-Quant_Research_Sim-000000?style=flat-square)
![Tata](https://img.shields.io/badge/Tata_Group-GenAI_Data_Analytics_Sim-1E4B8C?style=flat-square)
![Deloitte](https://img.shields.io/badge/Deloitte_Australia-Data_Analytics_Sim-86BC25?style=flat-square)

</div>

---

## GitHub Stats

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=utkarshizm&show_icons=true&theme=default&hide_border=true&count_private=true" width="48%" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=utkarshizm&layout=compact&hide_border=true&theme=default" width="48%" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=utkarshizm&hide_border=true&theme=default" width="60%" />

</div>

---

## Currently

```diff
+ Data Science · Machine Learning · Generative AI · RAG Applications
+ Data Engineering · PySpark · Azure Databricks · Delta Lake
+ Business Intelligence · Salesforce Agentforce
! Deepening: AI Agents · Advanced RAG · Production LLM Applications · Scalable Data Systems
```

<div align="center">

📫 **pandeyutkarsh060@gmail.com** — let's build something.

</div>

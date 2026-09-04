```
$ ./status_check.sh --engineer=utkarsh_pandey

DocSoft (RAG API)        prod       p95 2.16s      eval 6/6         OK
NYC Taxi ETL Pipeline    prod       3.5M rec/mo    anomaly caught   OK
Olist Revenue Analysis   shipped    94,398 cust    ROI +900%        OK
Salesforce Agentforce    certified  84 badges      4 superbadges    OK

$ echo $STATUS
open to AI / GenAI / Data Engineering internships
```

# Utkarsh Pandey

AI engineer specializing in retrieval-augmented generation and applied data systems, finishing a B.Tech in Electronics & Communication Engineering at JSS Academy of Technical Education (2023–2027).

Most of my work comes down to two problems: getting language models to give correct, sourced answers, and making sure the data feeding them doesn't quietly break under scale.

[Portfolio](https://utkarshizm.github.io/Portfolio/) / [LinkedIn](https://www.linkedin.com/in/utkarsh-pandey-076286298) / [Trailhead](https://www.salesforce.com/trailblazer/utcarssh) / pandeyutkarsh060@gmail.com

---

## Work

### 01. DocSoft (2026)
*A multi-tenant retrieval-augmented generation API, built with FastAPI, LangChain, and Pinecone.*

Deployed with Docker and CI/CD through GitHub Actions. Load-tested to 1.48s p50 / 2.16s p95 under concurrent traffic, where I also found and documented an unhandled rate-limit failure (429 turning into 500) at five simultaneous users. A deterministic evaluation harness confirmed the system resolved 6 of 6 test facts correctly with grounding, against 0 of 6 for the base model without retrieval, and it declined to answer when the context didn't support one.

`FastAPI` `LangChain` `Pinecone` `Docker` `GitHub Actions`
[Live](https://docsoft-tueu.onrender.com/docs) / [Source](https://github.com/utkarshizm/DocSoft)

### 02. NYC Taxi ETL Pipeline (2026)
*A Bronze-Silver-Gold pipeline on Azure Databricks, processing 3.5M+ trip records a month.*

While validating output I caught a single corrupted fare, $863,000 logged against a 1.6-mile trip, that was skewing monthly revenue estimates by roughly 5x, and added a validation filter so it can't slip through silently again. Runs on a scheduled Databricks Workflow with its own failure-alert step, and produces identical output across repeated runs on 2.8M+ rows.

`PySpark` `Databricks` `Delta Lake` `Unity Catalog`
[Source](https://github.com/utkarshizm/nyc-taxi-etl-pipeline)

### 03. Olist Revenue & Retention (2026)
*SQL through to a Streamlit front end, covering 94,398 customers and R$15.6M in revenue.*

Found a 23,082-customer segment responsible for 39.6% of that revenue but showing early churn signals, and modeled a reactivation campaign projected at roughly 900% ROI.

`SQL` `Python` `Streamlit`
[Source](https://github.com/utkarshizm/olist-revenue-retention)

### 04. Zomato Market Analysis (2026)
*51,717+ Bangalore restaurant listings, modeled in Power BI.*

Used DAX measures and geographic heat maps to find an underserved segment, ₹463 average cost and 3.7 stars, in the BTM Layout/HSR corridor, then built a cloud-kitchen entry strategy around it.

`Python` `Power BI` `DAX`
[Live](https://utkrsh.lovable.app/projects/zomato)

---

## Salesforce Agentforce

Agentblazer Champion & Innovator, 2026. 84 badges, four superbadges: Apex for Agentforce, Prompt Builder Templates, Data Stream Fundamentals, and Apex Callouts.

[Full Trailhead profile](https://www.salesforce.com/trailblazer/utcarssh)

---

## Also completed

Google AI Professional Certificate, Azure AI Essentials (Microsoft), SQL Advanced (HackerRank), GenAI 360 (Activeloop), GitHub Professional Certificate, Career Essentials in Data Analysis (Microsoft), and job simulations with JPMorgan Chase, Tata Group, and Deloitte Australia (Forage).

---

## Stack

Python, SQL, PySpark, FastAPI, and Docker for the build; LangChain, Pinecone, and the OpenAI and Gemini APIs for the AI layer; Databricks, Delta Lake, and Azure for data at scale; Power BI, Tableau, and Streamlit for analytics; Apex and Agentforce on the Salesforce platform.

---

Currently deepening AI agents, advanced RAG, and production LLM applications. Reach me at pandeyutkarsh060@gmail.com.

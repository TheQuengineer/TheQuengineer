# Quentin Thomas
**Senior Data Scientist | Causal Inference, A/B Testing & Decision Systems**  
Pittsburg, CA · [GitHub](https://github.com/TheQuengineer) · [Portfolio](https://thequengineer.github.io/TheQuengineer/)

I turn ambiguous product questions and messy behavioral data into defensible causal estimates, reliable experiments, and measurable retention gains. With 10+ years across data science and analytics—most recently leading and shipping ML/ranking systems as well as the NBA 75th ultimate draft algorithm at Warner Bros. Discovery / Bleacher Report. I treat pipelines and LLMs as means to an end, not the headline.

---

## Core Focus Areas

* **Causal Inference & Quasi-Experimentation:** Difference-in-Differences (DiD), Synthetic Control, Instrumental Variables (IV), Propensity Score Matching (PSM), and Bayesian networks (`PyMC`) when randomization isn't feasible.
* **A/B Testing & Experimentation:** Power/MDE sizing, CUPED variance reduction, sequential testing, switchback and cluster designs, interference/network checks, and guardrail metric architecture.
* **Decision & Ranking Systems:** Translating statistical models into production ranking, personalization, and evaluation frameworks for AI/RAG workflows.

---

## Selected Case Studies & Projects

### Alert Rank & Real-Time Content Experimentation (Bleacher Report / WBD)
* **Problem:** Ranking real-time alerts and trending feeds without trading short-term clicks for notification fatigue or churn.
* **Approach:** Framed ranking around controlled evaluation, statistical scoring, and retention guardrails across mobile surfaces.
* **Supporting stack:** Python 3.10, PySpark Structured Streaming, Databricks, Delta Lake, RocksDB.

### Sports Intelligence Agent & Evaluation (Databricks / Mosaic AI)
* **Problem:** Grounding LLM responses in sports data while catching retrieval drift and hallucinations.
* **Approach:** Built a RAG/agentic POC focused on evaluation criteria, attribution, and analytical utility before scaling.
* **Supporting stack:** Mosaic AI, Vector Search, MLflow, Unity Catalog.

### NBA 75th Anniversary Ultimate Draft Ranking (NBA on TNT)
* **Problem:** Comparing players across eras with mismatched pace, rules, and roles.
* **Approach:** Designed a transparent statistical ranking methodology unveiled live on broadcast ([Watch The Ultimate Draft on NBA.com](https://www.nba.com/watch/video/the-ultimate-draft-presented-by-hennessy))
* **Supporting stack:** Python, SQL.

### Quantitative Valuation Engine (`stock_valuator`)
* **Problem:** Point-estimate DCF models hide tail risk and assumption sensitivity.
* **Approach:** Built a CLI running 10,000-trial Monte Carlo DCF simulations to inspect distributions and downside bounds across equities and ETFs.
* **Supporting stack:** Python 3.10, NumPy/SciPy, probabilistic modeling.

---

## Technical Toolkit

* **Methods:** Causal inference, A/B testing, CUPED, causal reinforcement learning, Bayesian modeling (`PyMC`), Monte Carlo simulation.
* **Languages & Warehouses:** SQL (PostgreSQL, MySQL), Python 3.10, R, Snowflake.
* **Execution & MLOps:** PySpark, Databricks, Delta Lake, Airflow, MLflow, Docker, AWS.
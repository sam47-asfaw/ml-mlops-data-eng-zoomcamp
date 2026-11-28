# ML · MLOps · Data Engineering Zoomcamp Journey

My learning repository for the free, community-driven [DataTalks.Club](https://datatalks.club/) Zoomcamp courses. It holds my notes, homework solutions and projects as I work through each program, with room to add more courses later.

> **Goal:** Build end-to-end skills, from ingesting and transforming data, to training models, to deploying and monitoring them in production.

---

## 📚 Courses

| Course | Folder | Focus | Status |
|--------|--------|-------|--------|
| [Data Engineering Zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) | [`data-eng-zoomcamp/`](data-eng-zoomcamp/) | Pipelines, warehousing, batch & streaming | ⏳ Not started |
| [Machine Learning Zoomcamp](https://github.com/DataTalksClub/machine-learning-zoomcamp) | [`ml-zoomcamp/`](ml-zoomcamp/) | Classical ML, deep learning, model deployment | ⏳ Not started |
| [MLOps Zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) | [`mlops-zoomcamp/`](mlops-zoomcamp/) | Experiment tracking, orchestration, serving, monitoring | ⏳ Not started |
| _Future additions (see below)_ | — | — | 💡 Planned |

**Status legend:** ⏳ Not started · 🚧 In progress · ✅ Completed · 💡 Planned

---

## 🛠️ Data Engineering Zoomcamp

Learn to design, build and maintain data pipelines.

**Topics covered**
- **Containerization & Infrastructure as Code:** Docker, Docker Compose, PostgreSQL, Terraform
- **Cloud:** Google Cloud Platform (GCS, BigQuery)
- **Workflow orchestration:** e.g. Kestra / Airflow / Mage (varies by cohort)
- **Data ingestion:** dlt (data load tool)
- **Data warehousing:** BigQuery, partitioning and clustering
- **Analytics engineering:** dbt, data modeling, dashboards
- **Batch processing:** Apache Spark
- **Stream processing:** Apache Kafka / Redpanda
- **Final project:** an end-to-end data pipeline

**Progress**
- [ ] Module 1: Containerization & Infrastructure as Code
- [ ] Module 2: Workflow Orchestration
- [ ] Workshop: Data Ingestion
- [ ] Module 3: Data Warehousing
- [ ] Module 4: Analytics Engineering
- [ ] Module 5: Batch Processing
- [ ] Module 6: Streaming
- [ ] Final Project

---

## 🤖 Machine Learning Zoomcamp

Learn practical machine learning, from regression to deploying deep learning models.

**Topics covered**
- **Foundations:** NumPy, Pandas, ML basics
- **Regression and classification:** linear regression, logistic regression
- **Evaluation:** metrics, cross-validation, ROC/AUC
- **Deployment:** Flask/FastAPI, Docker, cloud deployment
- **Tree-based models:** decision trees, random forests, XGBoost
- **Deep learning:** neural networks and CNNs with TensorFlow/Keras or PyTorch
- **Serverless:** AWS Lambda
- **Kubernetes:** model serving with Kubernetes and KServe/TF Serving
- **Projects:** a midterm project and a capstone project

**Progress**
- [ ] Module 1: Introduction to ML
- [ ] Module 2: Regression
- [ ] Module 3: Classification
- [ ] Module 4: Evaluation Metrics
- [ ] Module 5: Deploying ML Models
- [ ] Module 6: Decision Trees & Ensemble Learning
- [ ] Midterm Project
- [ ] Module 8: Neural Networks & Deep Learning
- [ ] Module 9: Serverless Deep Learning
- [ ] Module 10: Kubernetes & TensorFlow Serving
- [ ] Capstone Project(s)

---

## ⚙️ MLOps Zoomcamp

Learn to take ML models from notebooks to reliable production systems.

**Topics covered**
- **Introduction:** environment setup, the MLOps maturity model
- **Experiment tracking & model registry:** MLflow
- **Workflow orchestration:** e.g. Prefect / Mage / Airflow (varies by cohort)
- **Model deployment:** batch, web service and streaming deployment
- **Model monitoring:** Evidently, Grafana
- **Best practices:** testing, linting, Makefiles, CI/CD, IaC
- **Final project:** an end-to-end MLOps pipeline

**Progress**
- [ ] Module 1: Introduction
- [ ] Module 2: Experiment Tracking & Model Management
- [ ] Module 3: Orchestration & ML Pipelines
- [ ] Module 4: Model Deployment
- [ ] Module 5: Model Monitoring
- [ ] Module 6: Best Practices
- [ ] Final Project

---

## 💡 Potential Future Additions

Other DataTalks.Club courses I may add:

- [ ] **[LLM Zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp):** LLMs, RAG, vector search, evaluation and monitoring
- [ ] **[Stock Markets Analytics Zoomcamp](https://github.com/DataTalksClub/stock-markets-analytics-zoomcamp):** financial data analysis and trading strategies
- [ ] **AI Dev Tools / AI Agents courses:** agentic workflows and AI-assisted development
- [ ] **[Open-source Data Engineering & ML workshops](https://datatalks.club/):** shorter, tool-specific sessions

To add a new course:
1. Create a folder named `<course-name>-zoomcamp/`
2. Add a row to the **Courses** table above
3. Add a section with its topics and a progress checklist

---

## 🗂️ Repository Structure

```
ml-mlops-data-eng-zoomcamp/
├── README.md
├── data-eng-zoomcamp/
│   ├── 01-docker-terraform/
│   ├── 02-workflow-orchestration/
│   ├── ...
│   └── project/
├── ml-zoomcamp/
│   ├── 01-intro/
│   ├── 02-regression/
│   ├── ...
│   ├── midterm-project/
│   └── capstone-project/
└── mlops-zoomcamp/
    ├── 01-intro/
    ├── 02-experiment-tracking/
    ├── ...
    └── project/
```

Each module folder will typically contain:
- `notes.md`: key concepts and takeaways
- `homework/`: homework solutions
- Notebooks, scripts and config files used in the module

---

## 🧰 Tech Stack

`Python` · `SQL` · `Docker` · `Terraform` · `GCP` · `AWS` · `BigQuery` · `dbt` · `Spark` · `Kafka` · `Scikit-learn` · `XGBoost` · `TensorFlow/Keras` · `PyTorch` · `Kubernetes` · `MLflow` · `Prefect/Airflow/Kestra` · `Evidently` · `Grafana` · `GitHub Actions`

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone <your-repo-url>
cd ml-mlops-data-eng-zoomcamp

# Create a virtual environment (example using uv; conda or venv also work)
uv venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
```

Each course folder may have its own `requirements.txt`, `pyproject.toml` or `docker-compose.yml`. See the README inside each folder for setup instructions.

---

## 📝 Learning in Public

DataTalks.Club encourages **learning in public**: sharing progress on LinkedIn, X/Twitter or a blog earns bonus points on homework. I'll link my posts here:

- _Coming soon_

---

## 🙏 Acknowledgements

Huge thanks to [DataTalks.Club](https://datatalks.club/), [Alexey Grigorev](https://github.com/alexeygrigorev) and all the instructors and community members who create and maintain these courses for free.

- 💬 [DataTalks.Club Slack](https://datatalks.club/slack.html)
- 📺 [DataTalks.Club YouTube](https://www.youtube.com/@DataTalksClub)

---

## 📄 License

The course materials belong to DataTalks.Club and their respective authors. My personal notes and solutions in this repository are free to use for learning.

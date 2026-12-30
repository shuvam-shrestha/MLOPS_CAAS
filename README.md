# MLOps – CAAS

An end-to-end **Data Engineering and MLOps project** focused on deploying and managing machine learning models through a containerised, cloud-ready architecture.

## Key Features
- **ML Model Serving:** FastAPI-based inference API.
- **Interactive Dashboard:** Streamlit-based model monitoring and visualisation.
- **Experiment Tracking:** MLflow for tracking machine learning experiments.
- **Containerisation:** Docker and Docker Compose for service orchestration.
- **Cloud Deployment:** AWS EC2 and S3 integration.
- **Testing:** Automated tests using Pytest.

## Tech Stack
Python | FastAPI | Streamlit | MLflow | Docker | AWS | Terraform | Pytest

## Project Architecture
The application consists of three main services:

1. **API:** ML inference server (Port 8000).
2. **Dashboard:** Interactive Streamlit interface (Port 8502).
3. **MLflow:** Experiment tracking interface (Port 5001).

## Run Locally

```bash
# Clone repository
git clone https://github.com/shuvam-shrestha/MLOPS_CAAS.git

cd MLOPS_CAAS

# Configure environment variables
cp .env.example .env

# Build and launch services
docker compose up --build -d
```

Access the services:

- API: http://localhost:8000
- Dashboard: http://localhost:8502
- MLflow: http://localhost:5001

## Project Structure
- `01_Proposal/` – Project proposal
- `02_Presentation/` – Project presentation
- `03_Data/` – Dataset and data resources
- `04_Scripts/` – Data engineering, ML and serving scripts
- `05_Reference/` – Supporting references
- `06_Handoff/` – Project handoff materials
- `07_Final/` – Final deliverables
- `infra/` – Infrastructure configuration
- `tests/` – Automated tests

---

**Project Focus:** End-to-end machine learning deployment, experiment tracking, containerisation, and cloud-based MLOps infrastructure.

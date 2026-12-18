# Insurance Premium Prediction API (FastAPI + Docker + AWS)

A production-ready, containerised Machine Learning microservice built with **FastAPI**, **Pydantic**, and **Docker** to predict health insurance premium risk categories (Low, Medium, High). This repository demonstrates an end-to-end MLOps pipeline—from serialized model inference to containerization and cloud deployment on AWS EC2.

---

## 📌 Project Overview

In health insurance, determining annual policy premiums depends on an individual's physical attributes, financial standing, and lifestyle factors. This repository provides a decoupled REST API that exposes a trained Machine Learning model (Random Forest Classifier) to deliver real-time insurance premium predictions.

Rather than running ML inference inside a monolithic script or dashboard, this service wraps the model inside an asynchronous **FastAPI** backend. Any client application—such as a React web application, iOS/Android mobile app, or Streamlit frontend—can interact with the model over standard HTTP using JSON payloads.

---

## ✨ Key Features

- **Decoupling Backend & Frontend**: Exposes model inference via standard HTTP REST endpoints using JSON protocols.
- **Strict Data Validation & Type Safety**: Powered by **Pydantic `BaseModel`**, ensuring incoming request payloads match required data types and numeric constraints before hitting the model.
- **Dynamic Feature Computation**: Automatically computes derived features on the fly (BMI calculation, Age Grouping, Lifestyle Risk scoring, and City Tier mapping) using Pydantic `@computed_field` decorators.
- **Input Sanitization**: Implements `@field_validator` functions to clean, strip whitespace, and normalize text inputs (e.g., city names to Title Case).
- **Production Infrastructure & Health Checks**: Includes dedicated `GET /` root messaging and machine-readable `GET /health` endpoints for cloud orchestrators and load balancers.
- **Rich Prediction Outputs**: Validates model output using a `PredictionResponse` schema that returns predicted risk categories, confidence scores, and class probability distributions.
- **Containerization**: Includes an optimized `Dockerfile` based on `python:3.10-slim` for consistent execution across development, testing, and cloud environments.

---

## 📁 Repository Structure

```text
insurance-premium-prediction-fastapi/
├── app.py                     # Main FastAPI application & endpoint routing
├── Dockerfile                 # Docker containerization specification
├── requirements.txt           # Frozen Python dependencies
├── .gitignore                 # Files and folders ignored by Git
│
├── schema/                    # Pydantic schemas for data validation
│   ├── user_input.py          # Input payload model & computed fields
│   └── prediction_response.py # Output response validation schema
│
├── config/                    # Static configuration data
│   └── city_tier.py           # City tier mappings (Tier 1, Tier 2, Tier 3)
│
└── model/                     # Machine Learning model binaries & helper functions
    ├── model.pkl              # Serialized trained model artifact
    └── predict.py             # Inference helper script
```

---

## 🛠️ API Specifications & Endpoints

### 1. Root Welcome Endpoint
* **Method & Path:** `GET /`
* **Description:** Provides a human-readable confirmation that the API is running.
* **Sample Response:**
  ```json
  {
    "message": "Insurance Premium Prediction API"
  }
  ```

### 2. Machine-Readable Health Check
* **Method & Path:** `GET /health`
* **Description:** Provides service status for load balancers and container orchestrators.
* **Sample Response:**
  ```json
  {
    "status": "OK",
    "model_version": "1.0.0",
    "model_loaded": true
  }
  ```

### 3. Model Inference Endpoint
* **Method & Path:** `POST /predict`
* **Description:** Receives user features, executes Pydantic validation and feature transformation, and returns the predicted insurance premium category.

#### Sample Request Payload:
```json
{
  "age": 35,
  "weight": 79.0,
  "height": 1.72,
  "income_lpa": 10.0,
  "smoker": false,
  "city": "Gurgaon",
  "occupation": "Business Owner"
}
```

#### Sample Response Payload:
```json
{
  "predicted_category": "Low",
  "confidence": 0.88,
  "class_probabilities": {
    "Low": 0.88,
    "Medium": 0.10,
    "High": 0.02
  }
}
```

---

## 🚀 Quick Start (Local Setup)

### Prerequisites
- Python 3.10+
- Git

### 1. Clone the Repository
```bash
git clone https://github.com/campusx-official/insurance-premium-prediction-fastapi.git
cd insurance-premium-prediction-fastapi
```

### 2. Create and Activate a Virtual Environment
```bash
# On Linux/macOS
python3 -m venv myenv
source myenv/bin/activate

# On Windows
python -m venv myenv
myenv\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the FastAPI Application
```bash
uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

### 5. Access Interactive Documentation
Open your browser and navigate to:
- **Swagger UI:** `/docs` (e.g. `localhost:8000/docs`)
- **ReDoc:** `/redoc` (e.g. `localhost:8000/redoc`)

---

## 🐳 Docker Deployment

### 1. Build the Docker Image
```bash
docker build -t insurance-api:latest .
```

### 2. Run the Docker Container
```bash
docker run -d -p 8000:8000 --name insurance-api-container insurance-api:latest
```

Verify that the container is running by visiting `localhost:8000/docs`.

---

## ☁️ Deploying on AWS EC2

1. **Launch EC2 Instance:** Provision an AWS EC2 instance (Ubuntu 22.04 LTS recommended) under the Free Tier.
2. **Configure Security Groups:** Add an Inbound Rule allowing **Custom TCP Traffic** on Port `8000` from `0.0.0.0/0`.
3. **Install Docker on EC2:**
   ```bash
   sudo apt update
   sudo apt install -y docker.io
   sudo systemctl start docker
   sudo systemctl enable docker
   ```
4. **Run Container on EC2:**
   ```bash
   sudo docker run -d -p 8000:8000 <your-dockerhub-username>/insurance-api:latest
   ```
5. **Access Live API:**
   The API will be publicly reachable at `http://<EC2-PUBLIC-IP>:8000/docs`.

---

## 🤝 Acknowledgments

Special thanks to **CampusX** for the educational tutorial series on FastAPI, Pydantic, and MLOps deployment workflows.

# CreditPathAI

CreditPathAI is a full-stack machine learning application for estimating loan default risk from customer and loan details. It combines a FastAPI prediction service, a serialized scikit-learn/XGBoost pipeline, and a React dashboard built with Vite.

The app gives a probability score, a simple risk level, and a recommended follow-up action so credit and recovery teams can move from model output to operational decision quickly.

## Features

- Real-time loan risk prediction through a FastAPI REST endpoint
- React dashboard with a form-driven workflow and visual risk output
- Trained ML pipeline loaded from `final_pipeline.pkl`
- Risk labels: Low, Medium, and High
- Action recommendations based on predicted default probability
- CORS-enabled backend for local frontend integration
- Jupyter notebooks for EDA, baseline modeling, and pipeline development

## Tech Stack

**Frontend**

- React
- Vite
- Axios
- Plotly / React Plotly
- CSS modules and component-level styles

**Backend and ML**

- Python
- FastAPI
- Uvicorn
- Pandas
- NumPy
- scikit-learn
- XGBoost
- Joblib

## Project Structure

```text
CreditPathAI/
|-- mainapi.py                         # FastAPI server and prediction endpoint
|-- feature_utils.py                   # Feature engineering helpers used by the model
|-- final_pipeline.pkl                 # Serialized ML pipeline
|-- requirements.txt                   # Python backend dependencies
|-- README.md
|-- advanced_model (1).ipynb           # Advanced model experiments
|-- basemodel.ipynb                    # Baseline model notebook
|-- edamain.ipynb                      # Exploratory data analysis
|-- pipeline.ipynb                     # Pipeline training workflow
|-- postgresql injection (1).ipynb     # Database/data loading exploration
|-- withoutencoding.ipynb              # Additional preprocessing/modeling notebook
|-- clean_loansfinal.csv.xls           # Dataset file
|-- final_data_cleaned.xls             # Cleaned dataset
|-- final_data_noscleaned.xls          # Additional cleaned dataset
|-- creditpath-ui/
|   |-- package.json
|   |-- vite.config.js
|   |-- index.html
|   |-- public/
|   |-- src/
|       |-- App.jsx
|       |-- main.jsx
|       |-- services/api.js
|       |-- components/
|       |   |-- Form.jsx
|       |   |-- Dashboard.jsx
|       |   |-- Charts.jsx
|       |-- assets/
|           |-- hero.png
```

## Getting Started

### Prerequisites

Install these before running the project:

- Python 3.10 or newer
- Node.js LTS
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/pranay-004/CreditPathAI.git
cd CreditPathAI
```

### 2. Set Up the Backend

Create and activate a virtual environment:

```bash
python -m venv .venv
```

On Windows:

```bash
.venv\Scripts\activate
```

On macOS/Linux:

```bash
source .venv/bin/activate
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
uvicorn mainapi:app --reload
```

The backend runs at:

```text
http://127.0.0.1:8000
```

API docs are available at:

```text
http://127.0.0.1:8000/docs
```

### 3. Set Up the Frontend

Open a second terminal:

```bash
cd creditpath-ui
npm install
npm run dev
```

The frontend runs at:

```text
http://localhost:5173
```

Use this frontend URL for the app. The React app calls the backend automatically.

## API Usage

Prediction endpoint:

```text
POST /predict
```

Example request body:

```json
{
  "age": 35,
  "income": 60000,
  "loanamount": 15000,
  "monthly_debt": 500,
  "creditscore": 700,
  "interestrate": 10.5,
  "monthsemployed": 60,
  "hascosigner": "yes",
  "employmenttype": "other",
  "maritalstatus": "married"
}
```

Example response:

```json
{
  "probability": 0.0303,
  "risk": "Low",
  "action": "Low Risk - Send Reminder"
}
```

## Important Notes

- Keep `final_pipeline.pkl` in the project root because `mainapi.py` loads it from there.
- The frontend expects the backend to be running at `http://127.0.0.1:8000`.
- If the model was trained with a different scikit-learn version, you may see a version warning when the backend starts. The server can still run, but retraining or pinning exact package versions is recommended for production.
- Do not commit `.venv`, `node_modules`, or generated cache files.

## Future Improvements

- Add model versioning and training metadata
- Add environment-based API URL configuration for deployment
- Add backend validation tests for `/predict`
- Add deployment setup for the API and frontend
- Replace local dataset files with cloud storage or release artifacts if repository size becomes a concern

## License

This project is available for learning and portfolio use. Add a formal license file before using it in production or distributing it widely.

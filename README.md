# CreditPathAI 🚀

CreditPathAI is an end-to-end Machine Learning ecosystem designed to assess and predict credit and loan default risk in real-time. It features a complete pipeline transitioning from Exploratory Data Analysis and Feature Engineering right through to a production-ready **FastAPI web server** and a beautifully designed, theme-toggleable **React (Vite) Dashboard**.

![CreditPath](https://img.shields.io/badge/Status-Active-success)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=FastAPI&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)

---

## 🌟 Key Features

*   **Real-time Risk Prediction:** Submits user credit profiles to a highly-trained machine learning pipeline via a fast REST API.
*   **Premium React Dashboard:** A highly interactive frontend built with Vite. It incorporates modern design patterns, a dynamic Plotly gauge chart, and seamless Light/Dark mode toggling mechanisms.
*   **Actionable Intelligence:** Returns not just a probability score, but translates it into actionable Risk Levels (Low, Medium, High) with strict management recommendations.
*   **Scalable ML Architecture:** Code is decoupled logically. Feature Engineering lives in modular utility files, and the model prediction relies on a standardized, serialized Scikit-learn `.pkl` format.

---

## 🏗️ Architecture & Project Structure

The project directory consists of Data Models, Jupyter Notebooks, API deployments, and the UI layout:

```text
creditpath/
│
├── mainapi.py                      # FastAPI deployment server and REST endpoints
├── feature_utils.py                # Standalone Feature Engineering scripts
├── final_pipeline.pkl              # Serialized Scikit-learn Pipeline (Processor + Estimator)
│
├── notebooks/                      # Iterative Modeling and EDA
│   ├── edamain.ipynb               # Exploratory Data Analysis
│   ├── pipeline.ipynb              # Production model pipeline construction
│   ├── basemodel.ipynb             # Baseline benchmarking (LogReg, Decision Trees)
│   ├── advanced_model (1).ipynb    # Advanced model tuning (XGBoost/LightGBM)
│   └── postgresql injection (1).ipynb 
│
├── datasets/                       
│   ├── final_data_cleaned.xls      # Cleaned and engineered training data
│   └── ...                         # Raw/Intermediate datasets
│
└── creditpath-ui/                  # React (Vite) Frontend Application
    ├── src/
    │   ├── components/             # React UI components (Dashboard, Form, Charts)
    │   ├── services/api.js         # Axios integration mappings
    │   └── App.jsx                 # Top-Level Layout and Theme Controllers
    └── index.html                  
```

---

## 🛠️ Technology Stack

**Frontend:**
*   React 18 (Vite Bundler)
*   React-Plotly.js (Dynamic Data Visualizations)
*   Vanilla CSS (Modern Custom Theme Properties & CSS Variables)
*   Axios

**Backend & Machine Learning:**
*   Python 3
*   FastAPI & Uvicorn
*   Scikit-Learn & Joblib
*   Pandas & NumPy

---

## 🚀 Getting Started

Follow these steps to deploy both the API and the User Interface simultaneously on your local machine.

### 1. Prerequisites
Ensure you have the following installed:
*   [Python 3.8+](https://www.python.org/downloads/)
*   [Node.js (LTS)](https://nodejs.org/)

### 2. Backend Installation (FastAPI)
1. Clone the repository and navigate to the project root.
   ```bash
   git clone https://github.com/your-username/creditpath.git
   cd creditpath
   ```
2. Install Python dependencies (ensure you are using a virtual environment if desired).
   ```bash
   pip install fastapi uvicorn pandas numpy scikit-learn joblib
   ```
3. Start the Local API Server.
   ```bash
   uvicorn mainapi:app --reload
   ```
   *The backend will now be actively listening on `http://127.0.0.1:8000`.*

### 3. Frontend Installation (React/Vite)
1. Open a new, separate terminal and navigate into the UI directory.
   ```bash
   cd creditpath/creditpath-ui
   ```
2. Install Node dependencies.
   ```bash
   npm install
   ```
3. Start the Vite Development Server.
   ```bash
   npm run dev
   ```

### 4. Open the App
The frontend is now running on your local machine! Open your browser and navigate to **[http://localhost:5173](http://localhost:5173)** to view the application in action.

---

## ⚖️ License
This project is open-source and available under the MIT License.

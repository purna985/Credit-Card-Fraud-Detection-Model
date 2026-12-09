# Credit Card Fraud Detection App built with Streamlit, FastAPI and Docker

[![Language](https://img.shields.io/badge/Python-darkblue.svg?style=flat&logo=python&logoColor=white)](https://www.python.org)
[![Framework](https://img.shields.io/badge/sklearn-darkorange.svg?style=flat&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![Framework](https://img.shields.io/badge/FastAPI-darkgreen.svg?style=flat&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Framework](https://img.shields.io/badge/Streamlit-red.svg?style=flat&logo=streamlit&logoColor=white)](https://streamlit.io)
![Docker](https://img.shields.io/badge/Docker-blue?style=flat&logo=docker&logoColor=white)

An end-to-end Machine Learning project that detects fraudulent credit card transactions. Built with FastAPI, Streamlit and Docker.



## Problem Statement
Credit card fraud is an inclusive term for fraud committed using a payment card, such as a credit card or debit card. The purpose may be to obtain goods or services or to make payment to another account, which is controlled by a criminal.

**This Streamlit App utilizes a Machine Learning model served as an API with FastAPI in order to detect fraudulent credit card transactions based on the following criteria: hours, type of transaction, amount, balance before and after transaction etc.**

## Data Preparation

Publicly accessible datasets on financial services are scarce, particularly in the growing field of mobile money transfers. Because financial transactions are inherently private, there are few publicly accessible datasets.

A synthetic dataset generated using the PaySim simulator was used to build the model. PaySim uses aggregated data from a private dataset to generate a synthetic dataset that resembles the normal operation of transactions and injects malicious behaviour to later evaluate the performance of fraud detection methods.

[Dataset Link](https://www.kaggle.com/datasets/ealaxi/paysim1)

### Modelling
Two classification algorithms were tested:

- Logistic Regression
- Random Forest

The final model used for the API is a **Random Forest Classifier** with an accuracy score of 0.99 and an F1 score of 0.86.

The full analysis and training process is in [Notebook/Credit_Card_Fraud_Detection.ipynb](Notebook/Credit_Card_Fraud_Detection.ipynb).

## Project Structure

```
├── app.py                  # FastAPI backend serving the model
├── streamlit_app.py        # Streamlit frontend
├── credit_fraud.pkl        # Trained Random Forest model
├── requirements.txt        # Frontend requirements
├── requirements_api.txt    # API requirements
├── backend/                # Docker setup for the API
├── frontend/               # Docker setup for the Streamlit app
├── docker-compose.yml
└── Notebook/               # Data analysis and model training
```

## Running on Local Machine :computer:

The saved model was trained with scikit-learn 1.0.2, so it needs **Python 3.9** and the pinned package versions.

1. Create a virtual environment with Python 3.9 and install the requirements:
```
py -3.9 -m venv .venv
.venv\Scripts\activate
pip install -r requirements_api.txt -r requirements.txt "altair<5"
```
On Windows, remove `uvloop` from `requirements_api.txt` first (it is not supported on Windows).

2. Start the API:
```
uvicorn app:app --port 8000
```
The API documentation is at http://localhost:8000/docs.

3. In a second terminal, start the Streamlit app:
```
streamlit run streamlit_app.py
```
The app is at http://localhost:8501. It sends requests to `http://127.0.0.1:8000/predict` by default; set the `API_URL` environment variable to use a different address.

### Example API request

```
curl -X POST http://127.0.0.1:8000/predict -H "Content-Type: application/json" -d "{\"step\":1,\"types\":4,\"amount\":181,\"oldbalanceorig\":181,\"newbalanceorig\":0,\"oldbalancedest\":0,\"newbalancedest\":0,\"isflaggedfraud\":0}"
```

Response: `["fraudulent"]`

Transaction types: 0 = Cash In, 1 = Cash Out, 2 = Debit, 3 = Payment, 4 = Transfer.

## Running with Docker

A **docker-compose.yml** file runs the API and the Streamlit app together as containers on a bridge network called `AIservice`.

1. Install Docker and Docker Compose.
2. Create the network:
```
docker network create AIservice
```
3. Build and start the containers:
```
docker-compose up -d --build
```
The API is at http://localhost:8000 and the Streamlit app at http://localhost:8501.

Logs can be inspected via:
```
docker-compose logs
```

---


# Phishing URL Detection System

An end-to-end, production-style machine learning pipeline that classifies URLs as **phishing** or **legitimate** based on 30 structural, domain, and behavioral features extracted from the URL and its webpage.

The project goes beyond model training — it implements a full MLOps lifecycle: data ingestion from MongoDB, schema validation, statistical drift detection, automated model selection with hyperparameter tuning, experiment tracking, and CI/CD deployment to the cloud.

## Pipeline Overview

- **Data Ingestion** — Pulls records from MongoDB Atlas, performs an 80/20 train-test split, and saves versioned artifacts
- **Data Validation** — Validates schema integrity and detects distribution drift between train and test sets using the Kolmogorov-Smirnov test
- **Data Transformation** — Handles missing values using KNN imputation inside a serialized sklearn Pipeline
- **Model Training** — Trains and tunes 5 classifiers (Random Forest, Gradient Boosting, Decision Tree, Logistic Regression, AdaBoost) using GridSearchCV, with an automated overfitting guard
- **Experiment Tracking** — Logs metrics and registers models via MLflow on DagsHub
- **Serving** — Exposes `/train` and `/predict` endpoints through a FastAPI application
- **Deployment** — Dockerized and deployed to AWS ECS via a 3-stage GitHub Actions CI/CD pipeline (build → ECR push → automated rollout)
- **Artifact Storage** — Syncs all training artifacts and final models to AWS S3 for durability and reproducibility

## Tech Stack

`Python` · `FastAPI` · `MongoDB` · `scikit-learn` · `MLflow` · `DagsHub` · `Docker` · `AWS (ECR, ECS, S3)` · `GitHub Actions`



### Network Security Projects For Phising Data

Setup github secrets:
AWS_ACCESS_KEY_ID=

AWS_SECRET_ACCESS_KEY=

AWS_REGION = us-east-1

AWS_ECR_LOGIN_URI = 788614365622.dkr.ecr.us-east-1.amazonaws.com/networkssecurity
ECR_REPOSITORY_NAME = networkssecurity


Docker Setup In EC2 commands to be Executed
#optinal

sudo apt-get update -y

sudo apt-get upgrade

#required

curl -fsSL https://get.docker.com -o get-docker.sh

sudo sh get-docker.sh

sudo usermod -aG docker ubuntu

newgrp docker

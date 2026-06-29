# Letter Recognition: Shallow Models vs. Ensemble Boosting

**Course**: Machine Learning and Artificial Intelligence  
**Authors**: Simone Giovanni Matraxia, Paolo Francesco Garrasi  

## Overview
This repository contains a collaborative Machine Learning project focused on the classification and recognition of alphabetical characters based on structural and geometric features extracted from pixel images. 

The core of the study compares the performance of traditional baseline classifiers against advanced algorithms based on Ensemble and Boosting logic. The objective is to correctly identify one of the 26 letters of the English alphabet (A-Z) by analyzing a set of 16 predictive numerical attributes.

## Dataset
The project utilizes the [UCI Letter Recognition Dataset (ID: 59)](https://archive.ics.uci.edu/dataset/59/letter+recognition). Each record describes statistical and spatial properties of a letter, such as box width/height, center of mass position, and pixel variance.

## Collaboration Structure
The software architecture and research phase were segmented into two distinct areas of expertise to optimize model development and hyperparameter tuning:

* **Shallow Models (Teammate's contribution):** Implementation, optimization, and validation of baseline classifiers, specifically Decision Tree (DT), K-Nearest Neighbors (KNN), and Support Vector Classifier (SVC).
* **Ensemble & Boosting Techniques (My contribution):** Design, development, and hyperparameter tuning of advanced aggregation models. My scope of responsibility covered the implementation of Random Forest, AdaBoost Classifier, and Gradient Boosting Classifier.

## Core Features & Technical Pipeline
* **Data Ingestion & Preprocessing:** Automated dataset retrieval via the UCI repository API and deterministic data partitioning into training (70%) and test (30%) sets using a fixed `RANDOM_STATE`.
* **Hyperparameter Tuning:** Systematic optimization of critical parameters for each algorithm through exhaustive hyperparameter space search using `GridSearchCV` and cross-validation.
* **Model Evaluation:** Extraction and comparison of final results on the unseen test set, formalized through Classification Reports (Precision, Recall, F1-Score) and Confusion Matrices visualization.

## File Structure
* `main.ipynb`: The core Jupyter Notebook containing the data pipeline, the training loops, the GridSearchCV implementation, and the final visual evaluations.
* `requirements.txt`: The standard list of Python dependencies required to run the environment.
* `pyproject.toml` & `uv.lock`: Project metadata and exact dependency versions managed via `uv` for reproducible environments.

## Technical Stack
* **Language**: Python
* **Environment**: Jupyter Notebook
* **Key Libraries**: `scikit-learn` (Modeling), `ucimlrepo` (Data ingestion), `pandas` & `numpy` (Data manipulation), `matplotlib` & `seaborn` (Data visualization)

## How to Build and Run

1. Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/simonematraxia/letter-recognition-ml.git
cd letter-recognition-ml
```

2. Set up the environment and install dependencies. You can choose one of the following methods:

**Option A: Using uv (Recommended)**
```bash
uv sync
```

**Option B: Using standard pip**
```bash
pip install -r requirements.txt
```

3. Launch a Jupyter server to inspect the training flows and metrics:
```bash
jupyter notebook main.ipynb
```
*(If you used Option A, run `uv run jupyter notebook main.ipynb` instead).*
# Health Care Cost Prediction

A beginer-friendly machine learning project that explores how patient demographic, lifestyles, and health-related information relate to annual healthcare expenses. The project uses python and scikit-learn to train the regression model.

# Project Overview

Healthcare expenses can differ from person to person. Factors like age, Body Mass Index(BMI) and chronic health condition may be associated with difference in annual healthcare expenses.

The Project uses a small patient dataset to explore the relationship and build model to predict annual healthcare cost. It compares linear regression, ridge regression, and random forest regression using held-out test set.

The project is intended for learning and experimentation. Its prediction should not be treated as medical, insurance, or financial advice.

# Problem Statement

The goal is to build model for the prediction of annual expenses on healcare using the following feature:

- Age
- BMI
- Smoking Status
- Chronic Condition Status

AnnualCost is the target variable, while PatientID is excluded because it is an identifier and does not contribute meaningful information to the model.

# Libraries Used

- Python – Main programming language
- Jupyter Notebook – Interactive development and analysis
- Pandas – Data loading and manipulation
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualizations
- Scikit-learn – Data preprocessing, model training, and evaluation

# Workflow

1. Data Loading and Inspection
2. Data Cleaning
3. EDA
4. Feature Selection
5. Data Processing
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Best Model Selection
10. Sample Prediction

# Getting Started

## Prerequisites

python 3 or later
Jupyter Notebook or JupyterLab or anaconda
pip

1. Clone the repository

   ```bash
   git clone https://github.com/RUPESH-YADRAJ/HealCare-Cost-Prediction.git
   ```

2. Create and activate a virtual environment

#### For MacOS

```bash
python -m venv env_file_name
source env_file_name/bin/activate
```

#### For Windows

```bash
python -m venv env_file_name
env_file_name\script\activate
```

3. install dependencies
   Create a requirements.txt file with:
   ```bash
   numpy
   pandas
   matplotlib
   seaborn
   scikit-learn
   jupyter
   ```
   Then install the packages:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Notebook

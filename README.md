# Student Performance Index Prediction

\<p align="center">   \*\*Predicting Student Performance Using Machine Learning\*\* \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python](https://img.shields.io/badge/Python-3.x-blue?logo=python)" alt="Python">   \<img src="[https://img.shields.io/badge/Machine%20Learning-Regression-orange] (https://img.shields.io/badge/Machine%20Learning-Regression-orange)" alt="Machine Learning">   \<img src="[https://img.shields.io/badge/Model-Multiple%20Linear%20Regression-green](https://img.shields.io/badge/Model-Multiple%20Linear%20Regression-green)" alt="Model">   \<img src="[https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit](https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit)" alt="Streamlit"> \</p>

## Project Overview

The **Student Performance Index Prediction** project is a Machine Learning application developed to predict a student's Performance Index based on various academic and lifestyle-related factors.

This project uses a **Multiple Linear Regression** algorithm to learn the relationship between student-related attributes and their performance.

The project includes data analysis, preprocessing, model training, performance evaluation, model saving, and an interactive web application built with Streamlit.

## Project Objectives

- Analyze student performance data.
- Perform Exploratory Data Analysis (EDA).
- Understand relationships between input features and student performance.
- Apply data preprocessing and feature selection.
- Develop a Multiple Linear Regression model.
- Evaluate the trained model using regression metrics.
- Build an interactive application for student performance prediction.

## Dataset Information

The project uses the `Student_Performance.csv` dataset.

It contains the following features:

| Feature                          | Description                                          |
| -------------------------------- | ---------------------------------------------------- |
| Hours Studied                    | Number of hours spent studying                       |
| Previous Scores                  | Student's previous academic scores                   |
| Extracurricular Activities       | Participation in extracurricular activities (Yes/No) |
| Sleep Hours                      | Average number of hours spent sleeping               |
| Sample Question Papers Practiced | Number of practice question papers completed         |

**Target Variable:** `Performance Index`

The model uses these five input features to predict the Performance Index.

## Machine Learning Approach

**Algorithm:** Multiple Linear Regression

The following workflow is implemented in the project:

1. Load the dataset using Pandas.
2. Explore the dataset and examine its statistical properties.
3. Preprocess the categorical feature.
4. Perform correlation analysis and data visualization.
5. Separate independent and dependent variables.
6. Split the dataset into training and testing sets.
7. Train the Multiple Linear Regression model.
8. Generate predictions using the trained model.
9. Evaluate model performance.
10. Save the trained model using Joblib.

## Model Evaluation

The trained model is evaluated using three regression metrics:

- **R² Score:** Measures how well the model explains variations in the target variable.
- **Mean Squared Error (MSE):** Measures the average squared prediction error.
- **Mean Absolute Error (MAE):** Measures the average absolute prediction error.

### Evaluation Results

| Metric              | Training Set | Testing Set |
| ------------------- | -----------: | ----------: |
| R² Score            |       98.87% |      98.90% |
| Mean Squared Error  |         4.17 |        4.08 |
| Mean Absolute Error |         1.62 |        1.61 |

The model achieves a testing R² score of **98.90%** on the dataset used in this project.

## Streamlit Web Application

The project includes an interactive Streamlit application that allows users to obtain student performance predictions.

The application:

- Accepts student-related input values.
- Loads the trained Machine Learning model.
- Uses the input features to generate a prediction.
- Displays the predicted Performance Index.

## Project Structure

```text
Student_Performance_Index/
│
├── Student_Performance.csv
│
├── student_performance_analysis.ipynb
│
├── student_performance_model.joblib
│
├── app.py
│
└── README.md
```

| File                                 | Description                                                                |
| ------------------------------------ | -------------------------------------------------------------------------- |
| `Student_Performance.csv`            | Dataset used for model development                                         |
| `student_performance_analysis.ipynb` | Notebook containing data analysis, preprocessing, training, and evaluation |
| `student_performance_model.joblib`   | Saved trained Machine Learning model                                       |
| `app.py`                             | Streamlit web application                                                  |
| `README.md`                          | Project documentation                                                      |

## Technologies Used

| Technology       | Purpose                                  |
| ---------------- | ---------------------------------------- |
| Python           | Core programming language                |
| NumPy            | Numerical operations                     |
| Pandas           | Data manipulation and analysis           |
| Matplotlib       | Data visualization                       |
| Seaborn          | Statistical visualization                |
| Scikit-learn     | Model training and evaluation            |
| Joblib           | Saving and loading the trained model     |
| Streamlit        | Building the interactive web application |
| Jupyter Notebook | Data analysis and experimentation        |

## Installation and Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/SahilKumar-003/Student_Performance_Index.git
```

### 2. Navigate to the Project Directory

```bash
cd Student_Performance_Index
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn streamlit joblib jupyter
```

## Running the Application

To launch the Streamlit application, execute:

```bash
streamlit run app.py
```

The application will open in your default web browser.

Enter the required student information to generate a predicted Performance Index.

## Running the Jupyter Notebook

To explore the complete data analysis and model development process, run:

```bash
jupyter notebook
```

Open `student_performance_analysis.ipynb` to explore the implementation.

## Author

**Sahil Kumar**

- GitHub: [@SahilKumar-003](https://github.com/SahilKumar-003)
- Repository: [Student_Performance_Index](https://github.com/SahilKumar-003/Student_Performance_Index)

---

\<p align="center">
&#x20; \*\*Thank you for visiting this project!\*\*
\</p>

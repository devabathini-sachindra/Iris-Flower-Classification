# 🌸 Iris Flower Classification | Machine Learning with Logistic Regression 

A beginner-friendly Machine Learning project that classifies Iris flowers into three different species based on their sepal and petal measurements using the Logistic Regression algorithm.

---

## 📌 Project Overview

The objective of this project is to build a supervised machine learning model capable of predicting the species of an Iris flower using four numerical flower measurements.

This project demonstrates the complete machine learning workflow, including data exploration, visualization, preprocessing, model training, prediction, and evaluation.

---

## 🎯 Objective

Build a Machine Learning classification model that can accurately classify Iris flowers into:

- Iris-setosa
- Iris-versicolor
- Iris-virginica

using their sepal and petal measurements.

---

## 📂 Dataset Information

- **Dataset:** Iris Dataset
- **Source:** Kaggle / Scikit-learn
- **Total Samples:** 150
- **Features:** 4
  - Sepal Length
  - Sepal Width
  - Petal Length
  - Petal Width
- **Target:** Species

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

## 📖 Project Workflow

1. Import Libraries
2. Load the Dataset
3. Dataset Exploration
   - Shape
   - Columns
   - Data Types
   - Missing Values
   - Duplicate Values
   - Descriptive Statistics
4. Exploratory Data Analysis (EDA)
   - Count Plot
   - Pair Plot
   - Box Plot
   - Correlation Heatmap
5. Data Preprocessing
   - Remove `Id` Column
   - Create Features (`X`) and Target (`y`)
   - Label Encoding
6. Train-Test Split (80:20)
7. Model Creation
8. Model Training
9. Model Prediction
10. Model Evaluation

---

## 📊 Exploratory Data Analysis

The dataset was analyzed using the following visualizations:

- Count Plot
- Pair Plot
- Box Plot
- Correlation Heatmap

These plots helped understand:

- Class distribution
- Relationships between features
- Presence of outliers
- Correlation among numerical features

---

## 🤖 Machine Learning Model

**Algorithm Used:** Logistic Regression

The model was trained using the training dataset and evaluated using unseen test data.

---

## 📈 Model Evaluation

**Evaluation Metric**

- Accuracy Score

**Result**

- ✅ Accuracy: **100% (1.00)**

---

## 🔍 Key Observations

- The dataset contains 150 flower samples.
- No missing values were found.
- No duplicate records were found.
- The dataset is perfectly balanced with 50 samples in each species.
- Petal measurements provide strong information for classifying flower species.
- Logistic Regression achieved 100% accuracy on the test dataset.

---

## ✅ Conclusion

This project successfully demonstrates the complete machine learning pipeline, starting from loading the dataset to evaluating the final model.

The Logistic Regression classifier achieved **100% accuracy** on the test dataset, showing that it is highly effective for the Iris flower classification problem.

---

## 🚀 Future Improvements

- Compare Logistic Regression with:
  - K-Nearest Neighbors (KNN)
  - Decision Tree
  - Random Forest
  - Support Vector Machine (SVM)
- Perform hyperparameter tuning.
- Deploy the model using Flask or Streamlit.

---

## 👨‍💻 Author

**Sachindra Chowdary Devabathini**

Second-Year B.Tech Student (Artificial Intelligence & Machine Learning)

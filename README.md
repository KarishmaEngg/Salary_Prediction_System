# 💼 Salary Prediction App using Ensemble Learning

A Machine Learning web application that predicts salary based on job position level using Ensemble Learning models.
The app is built with Python and deployed as a web interface using Streamlit.

---

## 🚀 Project Overview

This project demonstrates how ensemble machine learning algorithms can be used to predict salaries based on position levels.

The user can:

* Upload a dataset (CSV file)
* Select different ensemble models
* Predict salary based on position level
* Visualize actual vs predicted salaries using graphs

---

## 🧠 Machine Learning Models Used

This project uses ensemble learning techniques from scikit-learn:

* Random Forest Regressor
* Gradient Boosting Regressor
* AdaBoost Regressor

These models help improve prediction accuracy by combining multiple decision trees.

---

## 🛠 Technologies Used

* Python
* Streamlit – Web App Framework
* Pandas – Data Processing
* NumPy – Numerical Computation
* Seaborn – Data Visualization
* Matplotlib – Plotting Graphs
* scikit-learn – Machine Learning Models

---

## 📂 Project Structure

```
salary-prediction-app
│
├── app.py
├── Position_Salaries.csv
├── requirements.txt
└── README.md
```

---

## 📊 Dataset

The dataset contains information about:

| Position         | Level | Salary  |
| ---------------- | ----- | ------- |
| Business Analyst | 1     | 45000   |
| Manager          | 5     | 150000  |
| CEO              | 10    | 1000000 |

The model learns the relationship between **Position Level and Salary**.

---

## ⚙️ Installation

Clone the repository:

```
git clone https://github.com/your-username/salary-prediction-app.git
```

Move into the project folder:

```
cd salary-prediction-app
```

Install dependencies:

```
pip install -r requirements.txt
```

---

## ▶️ Run the Application

Start the Streamlit app using:

```
streamlit run app.py
```

Then open your browser and go to:

```
http://localhost:8501
```

---

## 📈 Features

* Interactive web interface
* Upload custom dataset
* Multiple ML model selection
* Real-time salary prediction
* Data visualization with graphs

---

## 🎯 Future Improvements

* Add more machine learning models
* Deploy the application online
* Add more datasets for better training
* Improve UI design

---

## 👩‍💻 Author

Karishma Singh
B.Tech Computer Science

---

## ⭐ If you like this project

Please consider giving it a **star** on GitHub.

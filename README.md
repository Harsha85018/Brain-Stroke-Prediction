# 🧠 Brain Stroke Prediction System

A machine learning-powered web application that predicts the likelihood of stroke based on patient health and lifestyle information. The application provides an intuitive interface for users to enter medical details and receive an instant stroke risk assessment.

## 📌 Overview

Stroke is one of the leading causes of death and long-term disability worldwide. Early identification of risk factors can help individuals take preventive measures and seek timely medical attention.

This project leverages machine learning and healthcare data to estimate stroke risk based on factors such as age, BMI, glucose level, smoking habits, hypertension, heart disease history, and other demographic information.

## 🚀 Features

- Stroke risk prediction based on user inputs
- BMI calculator
- Health counseling and awareness section
- Interactive and user-friendly web interface
- Machine Learning-based decision support
- Responsive design with healthcare-focused UI

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Python
- Flask

### Machine Learning & Data Processing
- Scikit-learn
- Pandas
- NumPy
- Pickle

## 📊 Dataset

The model was trained using a healthcare stroke dataset containing patient information such as:

- Gender
- Age
- Hypertension
- Heart Disease
- Marital Status
- Work Type
- Residence Type
- Average Glucose Level
- BMI
- Smoking Status

## 📁 Project Structure

```text
Brain-Stroke-Prediction/
│
├── app1.py
├── strokenew.pkl
├── Brain_Stroke_Prediction.ipynb
├── healthcare-dataset-stroke-data.csv
│
├── models/
│   ├── dt.sav
│   └── scaler.pkl
│
├── templates/
│   ├── index.html
│   ├── predict.html
│   ├── bmi.html
│   ├── counsel.html
│   └── cta.html
│
├── static/
│   ├── images/
│   ├── styles.css
│   ├── predictstyles.css
│   ├── bmistyles.css
│   └── ...
│
└── README.md
```

## ⚙️ Installation & Setup

### Clone the Repository

```bash
git clone https://github.com/Harsha85018/Brain-Stroke-Prediction.git
cd Brain-Stroke-Prediction
```

### Install Dependencies

```bash
pip install flask pandas numpy scikit-learn
```

### Run the Application

```bash
python app1.py
```

Open your browser and navigate to:

```text
http://127.0.0.1:5000
```

## 📷 Application Modules

### Home Page
Provides an overview of stroke awareness and project objectives.

### Stroke Prediction
Allows users to enter medical information and receive a stroke risk prediction.

### BMI Calculator
Calculates Body Mass Index and provides health guidance.

### Counseling Section
Offers information and recommendations for maintaining a healthy lifestyle and reducing stroke risk.

## 🎯 Learning Outcomes

- End-to-end Machine Learning workflow
- Data preprocessing and feature engineering
- Healthcare data analysis
- Flask web application development
- Model deployment using Python
- User interface design for healthcare applications

## 🔮 Future Improvements

- Deploy the application on cloud platforms such as AWS, Azure, or Render
- Integrate advanced machine learning models
- Add real-time patient monitoring features
- Improve model accuracy using larger healthcare datasets
- Add authentication and patient profile management

## 👨‍💻 Author

**Harshavardhan Reddy Kaditham**

Master of Science in Data Science  
Indiana University Bloomington

GitHub: https://github.com/Harsha85018

---

⭐ If you found this project useful, consider giving it a star!# Brain-Stroke-Prediction

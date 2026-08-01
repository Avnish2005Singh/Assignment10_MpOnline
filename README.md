# ❤️ Heart Disease Prediction using Machine Learning, Flask & Render

## 📌 Project Overview

This project demonstrates an end-to-end Machine Learning deployment workflow for predicting the risk of heart disease based on various clinical parameters. A Random Forest Classifier is trained using the Heart Disease dataset from Kaggle, saved using Joblib, and deployed as a REST API using Flask. The application is hosted on Render, making it publicly accessible for real-time predictions.

---

## 🎯 Objective

The objective of this project is to:

- Load and preprocess the Heart Disease dataset.
- Train a Machine Learning classification model.
- Evaluate the model using Accuracy Score.
- Save the trained model using Joblib.
- Develop a REST API using Flask.
- Deploy the application on Render.
- Understand the fundamentals of MLOps, including model packaging, version control, API development, and cloud deployment.

---

## 📊 Dataset

**Dataset:** Heart Disease Prediction Dataset

The dataset contains medical information of patients including:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate Achieved
- Exercise Induced Angina
- ST Depression (Oldpeak)
- Slope
- Number of Major Vessels (CA)
- Thalassemia

### Target Variable

- **0** → No Heart Disease
- **1** → Heart Disease Detected

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Flask
- Joblib
- Git & GitHub
- Render

---

## 📂 Project Structure

```
HeartDiseaseDeployment/
│
├── app.py
├── train_model.py
├── model.pkl
├── heart.csv
├── requirements.txt
├── README.md
├── Procfile
├── .gitignore
│
├── templates/
│   └── index.html
│
└── static/
```

---

## ⚙️ Data Preprocessing

The following preprocessing steps were performed:

- Loaded the dataset using Pandas.
- Displayed the first five records.
- Identified numerical features and target variable.
- Checked for missing values.
- Split the dataset into:
  - 80% Training Data
  - 20% Testing Data

---

## 🤖 Machine Learning Model

**Algorithm Used:**

- Random Forest Classifier

The trained model is saved as:

```
model.pkl
```

using Joblib.

---

## 📈 Model Performance

**Evaluation Metric:**

- Accuracy Score

**Accuracy Achieved:**

```
Approximately 89%
```

*(Your accuracy may vary slightly depending on the train-test split.)*

---

## 🚀 How to Run the Project Locally

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/HeartDiseaseDeployment.git
```

### 2. Navigate to the Project Folder

```bash
cd HeartDiseaseDeployment
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Train the Model

```bash
python train_model.py
```

### 5. Run the Flask Application

```bash
python app.py
```

Open your browser:

```
http://127.0.0.1:5000
```

---

# 🌐 Live Deployment

### Render Deployment URL

```
https://heart-disease-prediction-1-z470.onrender.com
```

---

## 📡 REST API Documentation

### Endpoint

```
POST /predict
```

### Complete URL

```
https://heart-disease-prediction-1-z470.onrender.com/predict
```

---

### Request Headers

```
Content-Type: application/json
```

---

### Sample JSON Request

```json
{
    "age": 63,
    "sex": 1,
    "cp": 3,
    "trestbps": 145,
    "chol": 233,
    "fbs": 1,
    "restecg": 0,
    "thalach": 150,
    "exang": 0,
    "oldpeak": 2.3,
    "slope": 0,
    "ca": 0,
    "thal": 1
}
```

---

### Sample Response

```json
{
    "prediction": "Heart Disease Detected"
}
```

---

## 🧪 Testing the API

The deployed REST API was tested successfully using **Postman**.

### Steps

1. Select **POST** request.
2. Enter the deployment URL:

```
https://heart-disease-prediction-1-z470.onrender.com/predict
```

3. Select **Body → Raw → JSON**.
4. Paste the sample JSON request.
5. Click **Send**.
6. Receive prediction in JSON format.

---

## ☁️ Deployment

The application has been deployed successfully on **Render**.

The deployment includes:

- Flask Web Application
- Trained Machine Learning Model
- REST API
- Public URL for Prediction

---

## 📚 Learning Outcomes

Through this project, I learned to:

- Perform data preprocessing using Pandas.
- Train and evaluate a Machine Learning classification model.
- Serialize models using Joblib.
- Develop REST APIs using Flask.
- Manage projects using Git and GitHub.
- Deploy Machine Learning applications on Render.
- Understand the basics of MLOps and cloud deployment.

---

## 🔮 Future Enhancements

- Add an interactive web interface for entering patient details.
- Perform hyperparameter tuning for improved accuracy.
- Deploy using Docker containers.
- Add input validation and better error handling.
- Store prediction history using a database.

---

## 📝 Conclusion

This project demonstrates the complete deployment lifecycle of a Machine Learning model, from data preprocessing and model training to API development and cloud deployment. A Random Forest Classifier was trained on the Heart Disease dataset and achieved good predictive performance for identifying patients at risk of heart disease. The trained model was serialized using Joblib and deployed as a REST API using Flask on Render, enabling real-time predictions through HTTP requests. During deployment, challenges such as dependency management, API routing, and cloud configuration were addressed successfully. Overall, this project provided practical exposure to MLOps concepts, including model packaging, version control using GitHub, API development, and cloud deployment, which are essential for building scalable and production-ready Machine Learning applications.

---

## 👩‍💻 Author

**Avnish Singh**

B.Tech Computer Science and Engineering

VIT Bhopal University

---

## 🔗 Project Links

### GitHub Repository

```
https://github.com/Avnish2005Singh/Assignment10_MpOnline.git
```

### Render Deployment

```
https://heart-disease-prediction-1-z470.onrender.com
```

# Symptom-Based  Medicine Recommender 🩺

A web application built with Python and Flask that uses a machine learning model to predict diseases based on user-inputted symptoms and recommends relevant information.

## 🌟 About The Project

In the age of information overload, getting clear, initial insights into health symptoms can be challenging. This project aims to solve that problem by providing a user-friendly platform where users can:
* Enter the symptoms they are experiencing.
* Receive a prediction for the most likely disease.
* Get comprehensive information about the predicted disease, including a description, recommended precautions, and general advice.

**This project serves as a practical demonstration of deploying a machine learning model in a real-world web application.**

---

## ✨ Key Features

* **Symptom-Based Prediction:** Utilizes a trained machine learning model to diagnose diseases.
* **User-Friendly Interface:** A clean and simple UI built with HTML and Bootstrap for easy interaction.
* **Comprehensive Information:** Provides detailed descriptions, precautions, and wellness tips for predicted conditions.
* **Powered by Scikit-learn:** Leverages powerful ML libraries for model training and prediction.

---

## 🛠️ Tech Stack

* **Backend:** Flask (Python)
* **Machine Learning:** Scikit-learn, Pandas, NumPy
* **Frontend:** HTML, CSS, Bootstrap

---

## ⚙️ How It Works

The application follows a simple but effective pipeline:

1.  **Data Preprocessing:** The model was trained on a cleaned and preprocessed dataset containing various symptoms and their corresponding diseases.
2.  **Model Training:** A **Decision Tree Classifier** (or specify your model) was trained on this dataset to learn the patterns connecting symptoms to specific conditions.
3.  **User Input:** The user selects their symptoms from a list in the web interface.
4.  **Prediction:** The trained model takes the user's symptoms as input and predicts the most probable disease.
5.  **Display Results:** The application displays the predicted disease along with helpful information fetched from a supplementary dataset.

---



## ⚠️ Disclaimer

This application is for educational and informational purposes only. **It is not a substitute for professional medical advice, diagnosis, or treatment.** Always seek the advice of your physician or another qualified health provider with any questions you may have regarding a medical condition.
Rock vs Mine Prediction 
   >>>>>Project Overview<<<<<<<<

This project predicts whether an object detected by sonar signals is a Rock or a Mine.
It is a binary classification problem solved using Logistic Regression in Python.

⚙️ Technologies Used

Python

Pandas, NumPy → Data handling

scikit-learn → Logistic Regression, Train-Test Split, Accuracy Evaluation

Google Colab → Development Environment

📂 Dataset

Features: 60 numeric values per instance (sonar frequencies)

Target:

R → Rock

M → Mine (metal cylinder)

🔑 Project Workflow

Load dataset (CSV file).

Preprocess data (features & labels).

Split dataset into train and test sets (e.g., 80% train, 20% test).

Train Logistic Regression model.

Predict results on test data.


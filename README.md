# Task 9: Credit Card Fraud Detection using Random Forest

### Project Overview
This project focuses on detecting fraudulent credit card transactions using **Ensemble Learning**. Given the extreme imbalance in the dataset (where fraud cases are rare), I implemented a **Random Forest Classifier** to improve detection accuracy and recall compared to a baseline Logistic Regression model.

---

### Implementation Steps
Following the "Mini Guide" from the Task 9 PDF:
1.  **Data Inspection:** Analyzed the class distribution to understand the severity of the data imbalance.
2.  **Stratified Splitting:** Split the data into training (80%) and testing (20%) sets using `stratify=y` to ensure the fraud-to-normal ratio remained consistent in both sets.
3.  **Baseline Modeling:** Trained a Logistic Regression model as a performance benchmark.
4.  **Ensemble Modeling:** Built a Random Forest model with 100 estimators to capture complex patterns in the transaction data.
5.  **Performance Evaluation:** Used Precision, Recall, and F1-Score instead of simple accuracy, as accuracy is misleading for imbalanced datasets.
6.  **Feature Importance:** Generated a plot to identify which transaction variables are the strongest indicators of fraud.
7.  **Model Deployment Preparation:** Saved the final model as a `.pkl` file for future use.

---

### Key Findings & Visuals
* **Top Fraud Indicators:** The feature importance plot revealed that certain PCA-transformed variables (V-components) are critical for identifying fraud.
* **Model Superiority:** The Random Forest model significantly reduced the number of False Negatives (missed fraud) compared to the baseline model.



---

### Interview Questions Answered
* **Why is accuracy misleading in fraud detection?** In a dataset where 99.9% of transactions are normal, a model that always predicts "Normal" will have 99.9% accuracy but fail to detect any fraud.
* **What is Random Forest?** An ensemble of multiple Decision Trees that work together to provide a more stable and accurate prediction through "bagging."
* **What is Ensemble Learning?** The technique of combining predictions from multiple models to achieve better performance than any single model could.
* **What is n_estimators?** It represents the number of individual decision trees in the forest.
* **What is SMOTE?** A technique used to balance datasets by generating synthetic examples of the minority class (fraud) to help the model learn better patterns.



---

### Deliverables
* `Elevate_Labs_Task_9.ipynb`: Full analysis and visualization notebook.
* `fraud_detection_model.pkl`: The saved Random Forest model.
* `README.md`: Project documentation.

---

### Technologies Used
* **Python** (Pandas, NumPy)
* **Scikit-Learn** (RandomForestClassifier, Joblib)
* **Matplotlib & Seaborn**

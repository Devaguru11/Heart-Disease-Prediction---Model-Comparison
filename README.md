# Heart Disease Prediction - Model Comparison

## 🎯 Objective
To compare the performance of different machine learning models — **SVM, Decision Tree, Random Forest, and XGBoost** — on the Heart Disease dataset using their default parameters and evaluate them based on classification accuracy.

---

## 🧠 Theory
- **SVM:** Finds an optimal hyperplane for classification; works well in high-dimensional spaces.
- **Decision Tree:** Tree-based model; easy to interpret but prone to overfitting.
- **Random Forest:** Ensemble of multiple trees; reduces overfitting and improves accuracy.
- **XGBoost:** Gradient boosting algorithm that builds trees sequentially; highly efficient and accurate.

---

## ⚙️ Technologies Used
- **Python**
- **Pandas**, **NumPy**
- **Matplotlib**, **Seaborn**
- **scikit-learn**
- **XGBoost**
- **Jupyter Notebook / Google Colab**

---

## 🧩 Implementation
The dataset is loaded and preprocessed using StandardScaler. It is split into training and testing sets, and models — SVM, Decision Tree, Random Forest, and XGBoost — are trained with default parameters. Each model is evaluated based on accuracy and classification reports. Finally, results are compared using a bar chart to determine the best-performing model.

---

## 📊 Result
XGBoost achieved the highest accuracy among all models, followed by Random Forest and SVM, while Decision Tree performed the lowest due to overfitting.

---

## 🗂️ Project Structure

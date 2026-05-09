# Cardiovascular Disease Prediction using Machine Learning 🫀

This project implements and compares advanced Machine Learning models to predict the presence of cardiovascular disease (CVD) based on clinical patient data. 

## 📌 Abstract
Early detection of Cardiovascular Disease is critical for reducing mortality rates. This project evaluates several computational models, specifically focusing on **Random Forest** and **Artificial Neural Networks (ANN)**. Based on 2025 research methodologies, the models aim to maximize **Recall** to minimize false negatives in a clinical setting. The Random Forest model achieved a stability accuracy of **94%**, while the ANN proved highly effective at identifying high-risk cases.

## 🛠️ Tech Stack
* **Language:** Python
* **Environment:** Google Colab
* **Libraries:** Scikit-learn, TensorFlow/Keras, Pandas, NumPy, Matplotlib, Seaborn
* **Algorithms:** Random Forest, Artificial Neural Networks (ANN), XGBoost

## 📊 Key Features
* **Data Preprocessing:** Includes feature scaling, handling of outliers, and age conversion from days to years.
* **Model Comparison:** Comparison between ensemble methods and deep learning architectures.
* **Feature Importance:** Analysis of which clinical factors (like Blood Pressure and Cholesterol) most influence the prediction.
* **Cross-Validation:** 10-fold cross-validation to ensure model stability across different data subsets.

## 🚀 How to Run
1. Open the `.ipynb` file in **Google Colab**.
2. Upload the dataset (`cardio_train.csv` or similar) to the Colab runtime.
3. Run all cells to train the models and view the performance metrics.

## 📈 Results
| Model | Accuracy | Recall | ROC-AUC |
| :--- | :--- | :--- | :--- |
| **Random Forest** | 94% | 0.76 | 95% |
| **ANN** | 89% | 0.79 | 91% |

## 📚 References
1. *PREDICTION OF CARDIOVASCULAR DISEASE USING MACHINE LEARNING METHODS* (2025).
2. *Optimizing heart disease diagnosis with advanced machine learning models: a comparison of predictive performance* (2025).

---
**Author:** Adrija Mitra  
**University:** VIT Bhopal University  
**ID:** 24BCE10875

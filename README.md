# 🧠 Obesity Prediction using Machine Learning  

### OCTWAVE 2.0 Kaggle Challenge  
**Competition Link:** [🔗 Kaggle - OCTWAVE 2.0 Obesity Challenge](https://www.kaggle.com/t/16b5fd4e6b7042e7a14d81f4424b1607)  

---

## 📘 Overview  

This project was developed for the **OCTWAVE 2.0** data science competition organized by the **University of Moratuwa IEEE Student Branch** in collaboration with the **IEEE Industry Applications Society (IAS) Chapter**.  

The objective of this competition is to **predict the obesity level** of individuals based on various physiological, behavioral, and dietary attributes using machine learning algorithms.  

---

## 🧩 Problem Statement  

Given a dataset containing personal attributes such as eating habits, physical condition, and daily activity, the goal is to **classify individuals into obesity categories**, including:  

- Underweight  
- Normal Weight  
- Overweight  
- Obese  

This is a **multi-class classification problem**.

---

## 📊 Dataset  

The dataset was provided through the competition on Kaggle.  
It includes **categorical** and **numerical** features related to lifestyle and health factors.

| Feature | Description |
|----------|-------------|
| Gender | Male / Female |
| Age | Age of individual |
| Height, Weight | Physical attributes |
| Family History | Presence of obesity in family |
| Physical Activity | Exercise and activity level |
| Caloric Intake | Eating habits, frequency, and quality |
| ... | Additional behavioral features |

---

## ⚙️ Approach  

The workflow followed in this project:

1. **Data Preprocessing**
   - Handling missing values  
   - Encoding categorical variables  
   - Feature scaling using `StandardScaler` or `MinMaxScaler`

2. **Exploratory Data Analysis (EDA)**
   - Understanding feature correlations  
   - Identifying class imbalances  
   - Outlier detection and normalization  

3. **Model Training**
   - Baseline models: Logistic Regression, Decision Tree, Random Forest  
   - Advanced models: XGBoost, LightGBM, CatBoost  
   - Ensemble techniques for final tuning  

4. **Model Evaluation**
   - Metrics: Accuracy, Precision, Recall, F1-score  
   - Cross-validation and Kaggle leaderboard evaluation  

---

## 🧠 Model Performance  

| Submission File | Description | Public Score | Private Score |
|-----------------|--------------|--------------|----------------|
| `submission_1.csv` | Baseline Random Forest model | 0.76171 | 0.76293 |
| `submission_2.csv` | Feature-tuned model | 0.77734 | 0.75459 |
| `obesity_submission_20251006_190938.csv` | LightGBM tuned | 0.78906 | 0.76126 |
| `submission_1759756932.770665.csv` | Ensemble XGBoost + Random Forest | 0.78906 | 0.76126 |
| `submission_1759756728.9116893.csv` | CatBoost optimized | 0.78515 | 0.76293 |
| `submission_20251006_211552.csv` | Final after-deadline version | **0.78906** | **0.76961** |

🏅 **Best Public Score:** 0.78906  
🏆 **Best Private Score:** 0.76961  

---

## 🧰 Technologies Used  

- **Python 3.10+**  
- **Libraries:**
  - `pandas`, `numpy`, `matplotlib`, `seaborn`
  - `scikit-learn`
  - `xgboost`, `lightgbm`, `catboost`
  - `joblib` for model persistence  
- **Environment:** Kaggle Notebook / Jupyter  

---

## 🚀 How to Run  

1. **Clone the repository:**
   ```bash
   git clone https://github.com/lakaThabrew/Obesity_ML.git
   cd Obesity_ML

2. **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3. **Run the Jupyter Notebook:**
    ```bash
    jupyter notebook Obesity_Prediction.ipynb
    ```

4. **Generate predictions for test data:**
    ```bash
    python predict.py --input test.csv --output submission.csv
    ```

## 📈 Results Visualization

- Performance was iteratively improved through:
- Hyperparameter tuning
- Feature engineering
- Model ensembling and voting
- Cross-validation feedback

- **The final submission achieved a public leaderboard score of 0.78906 and a private score of 0.76961.**


### Special thanks to the OCTWAVE 2.0 organizing committee for hosting this amazing data science competition.

## 📫 Contact

Author: Chulanka Lakmana Thabrew

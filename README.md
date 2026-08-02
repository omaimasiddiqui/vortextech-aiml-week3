# 🏡 House Price Prediction & Customer Segmentation

The objective of this project is to apply both **supervised** and **unsupervised** machine learning techniques to a real-world housing dataset, demonstrating the complete workflow from data preprocessing to model evaluation and visualization.

---

# 📖 Project Overview

This project includes two key machine learning tasks:

### 📈 Regression

A **Random Forest Regressor** is trained to predict house sale prices based on property features. The model is evaluated using standard regression metrics to measure prediction performance.

### 📊 Clustering

The **K-Means Clustering** algorithm is applied to identify natural groupings within the housing dataset. The optimal number of clusters is determined using the **Elbow Method**, and the results are visualized using a 2D scatter plot.

---

# 📂 Dataset

**AmesHousing.csv**

The Ames Housing dataset contains detailed information about residential properties, including structural features, location, and sale prices.

---

# 📁 Project Structure

```text
vortextech-aiml-week3/
│
├── data/
│   └── AmesHousing.csv       # The dataset used for modeling
├── images/
│   ├── elbow method.png      # Visualization of the optimal k-value
│   └── k-means.png           # 2D scatter plot of the final clusters
├── README.md                 # Project documentation
└── week3.ipynb               # Main Jupyter Notebook with code and analysis
```

---

# 🛠 Technologies Used

- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

# 🚀 Installation

## 1. Clone the Repository

```bash
git clone https://github.com/omaimasiddiqui/vortextech-aiml-week3.git

cd vortextech-aiml-week3
```

---

## 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

# ▶️ Running the Project

1. Ensure `AmesHousing.csv` is accessible.

2. Launch Jupyter Notebook:

```bash
jupyter notebook
```

3. Open:

```
week3.ipynb
```

4. Click **Run All** to execute every cell sequentially.

---

# 📊 Machine Learning Workflow

### Data Preprocessing

- Data loading
- Missing value handling
- Feature selection
- Data preparation

### Regression

- Random Forest Regressor
- Model training
- Prediction
- Evaluation using:
  - RMSE (Root Mean Squared Error)
  - R² Score

### Clustering

- Feature scaling
- K-Means Clustering
- Elbow Method
- Cluster visualization

---

# 📈 Results

### Regression

The Random Forest Regressor successfully captured the non-linear relationships between housing features such as:

- Living Area
- Basement Size
- Year Built

and accurately predicted the final sale price.

### Clustering

Using the **Elbow Method**, the optimal number of clusters was determined to be **3**.

The resulting clusters roughly represent:

- 🏠 Budget Homes
- 🏡 Mid-range Family Homes
- 🏛 Luxury Homes

---

# 🎯 Learning Outcomes

Through this project, I gained practical experience with:

- Supervised Machine Learning
- Unsupervised Machine Learning
- Regression Modeling
- K-Means Clustering
- Model Evaluation
- Data Visualization
- Feature Engineering
- Exploratory Data Analysis (EDA)

---

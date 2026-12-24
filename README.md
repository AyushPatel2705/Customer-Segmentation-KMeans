# Customer Segmentation Using K-Means Clustering

## 📌 Project Overview

This project performs customer segmentation using the **K-Means Clustering** algorithm. It groups customers based on their income and total spending behaviour to identify different customer segments.

## 🎯 Objectives

- Analyze customer marketing data.
- Handle missing values.
- Detect and remove income outliers using the IQR method.
- Calculate total customer spending.
- Apply K-Means clustering.
- Visualize customer segments and cluster centroids.
- Explore customer clusters using PCA.

## 🛠️ Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- K-Means Clustering
- Principal Component Analysis (PCA)

## 📂 Project Structure

```text
Customer-Clustering-KMeans/
├── data/
│   └── marketing_campaign.csv
├── notebooks/
│   └── Customer_Clustering.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Customer-Clustering-KMeans.git
```

### 2. Navigate to the Project

```bash
cd Customer-Clustering-KMeans
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/Customer_Clustering.ipynb` and run the cells.

## 🔍 Project Workflow

1. Load the marketing campaign dataset.
2. Inspect and handle missing values.
3. Analyze the dataset using descriptive statistics.
4. Detect income outliers using the IQR method.
5. Calculate total spending across product categories.
6. Analyze the relationship between income and spending.
7. Apply K-Means with four clusters.
8. Visualize customer groups and centroids.
9. Use PCA to visualize the clusters.

## 📊 Machine Learning Algorithm

**K-Means Clustering**

The notebook uses four clusters to segment customers based on:

- Income
- Total Spending

## 📈 Visualization

The project includes:
- Income box plots
- Income vs. total spending scatter plot
- Customer segmentation with cluster centroids
- PCA-based cluster visualization

## 🚀 Future Improvements

- Use the Elbow Method to determine the optimal number of clusters.
- Evaluate clustering using the Silhouette Score.
- Build an interactive dashboard using Streamlit.
- Improve clustering with feature scaling.

## 👨‍💻 Author

**Your Name**

GitHub: https://github.com/YOUR_USERNAME

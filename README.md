# 🛍️📊 Mall Customer Segmentation – DBSCAN
![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)  
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-1.2-orange?logo=scikit-learn)  
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)  
![License](https://img.shields.io/badge/License-MIT-green)  

End-to-end ML project | **DBSCAN Clustering** for segmenting mall customers  
Built by Abdelrahman Alabadla • Jan 2026  
Email: abdelrahmanalabadla@gmail.com  

---

## 🚀 Project Overview
Segments mall customers based on **Annual Income** and **Spending Score** using **DBSCAN**, a density-based clustering algorithm. Demonstrates a full ML pipeline:  

- Loading & inspecting dataset  
- Handling missing values & cleaning data  
- Selecting key features for clustering  
- Standardizing features using **StandardScaler**  
- Determining optimal `eps` using **k-distance graph**  
- Applying **DBSCAN** and assigning cluster labels  
- Visualizing clusters and outliers  

---

## 📁 Dataset – Mall_Customers.csv
Dataset contains information about mall customers:

| Feature                 | Description |
|-------------------------|------------|
| CustomerID              | Unique identifier for each customer |
| Genre                   | Gender of the customer |
| Age                     | Age of the customer |
| Annual Income (k$)      | Annual income in thousands of dollars |
| Spending Score (1-100)  | Spending score assigned by the mall based on customer behavior |

> **Note:** For GitHub upload, large datasets can be sampled or compressed.

---

## 📊 Clustering & Results
- **Model:** DBSCAN  
- **Parameters:** `eps=0.6`, `min_samples=4`  
- **Clusters Found:** Multiple dense groups + outliers (-1 label)

  
**Cluster Analysis:**

| Cluster | Description |
|---------|------------|
| 0       | Main customer cluster (majority of points, 195 customers) |
| -1      | Outliers / noise (customers not fitting the main pattern, 5 customers) |

---

## 💡 Observations
- DBSCAN identifies dense groups without needing to specify cluster numbers  
- Detects **outliers** automatically (label -1)  
- Customers with similar income and spending are grouped naturally  
- Useful for targeted marketing strategies based on customer behavior  

---

## 💻 Technologies Used
- Python 3.x  
- pandas, NumPy  
- Scikit-learn (`DBSCAN`, `NearestNeighbors`, `StandardScaler`)  
- Matplotlib for visualization  
- Jupyter Notebook  

---


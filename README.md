# Machine Learning : Clustering

## Introduction  
This project demonstrates various **machine learning techniques** including **unsupervised clustering**, **dimensionality reduction**, and **supervised classification**.  
The goal is to explore datasets, visualize them in 2D and 3D, apply different algorithms, and evaluate their performance.  

Key objectives:  
- Learn and apply **K-Means, Hierarchical, and DBSCAN clustering**.  
- Reduce high-dimensional data using **PCA** and visualize clusters.  
- Perform **classification** using **SVC, KNN, and XGBoost**.  
- Understand model evaluation metrics: Accuracy, Precision, Recall, F1-score.  

---

## Tasks Done  

### 1. Data Preprocessing  
- Loaded datasets using `pandas`.  
- Handled labels (`-1 → 0`) for classification tasks.  
- Split data into **train and test sets**.  
- Standardized features using `StandardScaler`.  

---

### 2. Clustering Tasks  

#### K-Means Clustering  
- Applied K-Means on datasets.  
- Used **Elbow method** to determine optimal clusters.  
- **2D Visualization of clusters:**  

![K-Means 2D](Images/K_Means.png)  

#### Hierarchical Clustering  
- Applied agglomerative clustering with different linkage methods.  
- Visualized **dendrograms** to understand cluster formation.  
- **2D Visualization of clusters:**  

![Hierarchical 2D](Images/Hierarchical.png)  

#### DBSCAN  
- Applied DBSCAN to detect **dense clusters** and **outliers**.  
- **2D Visualization of clusters:**  

![DBSCAN 2D](Images/DBSCAN.png)  

---

### 3. Dimensionality Reduction (PCA)  
- Reduced high-dimensional datasets to **2D and 3D** for visualization.  
- Plotted **cumulative explained variance** to choose the number of components.  
- Visualized top features contributing to each principal component.  

---

### 4. Supervised Classification  
- Trained **SVC, KNN, and XGBoost** models using pipelines.  
- Evaluated models using metrics:  
  - Accuracy  
  - Precision (weighted)  
  - Recall (weighted)  
  - F1-score (weighted)  
- Handled high-dimensional data and label encoding.  

---

### 5. Visualization  
- 2D scatter plots for clusters and PCA projections.  
- 3D scatter plots using `mpl_toolkits.mplot3d`.  
- Cumulative variance plots for PCA.  
- Color-coded clusters for easy interpretation.  

---

## Conclusion  
- **Hierarchical and K-Means clustering** are effective for different types of datasets: K-Means works best for spherical clusters, Hierarchical gives insight into nested cluster structure.  
- **DBSCAN** is useful for **irregular clusters** and **outlier detection**.  
- **PCA** helps reduce high-dimensional data while preserving variance, enabling effective visualization.  
- Among classifiers, **XGBoost often performs best**, but SVC and KNN are strong alternatives for smaller datasets.  
- Visualizations in **2D and 3D** provide better insight into cluster separations and data structure.  

---

## Requirements  
```txt
numpy
pandas
scikit-learn
matplotlib
scipy
xgboost
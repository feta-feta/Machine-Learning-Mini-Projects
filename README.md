# Machine Learning HomeWorks & Mini-Projects

Welcome to my Machine Learning repository! 

This repository is a collection of my homework assignments and mini-projects completed during the **Machine Learning (Spring 2025)** course at the **University of Tehran**, instructed by **Dr. Mostafa Tavassolipour** and **Dr. Mohammad-Reza A. Dehaqani**. Instead of large-scale applications, this space focuses on specific, targeted implementations of various algorithms, data preprocessing techniques, and model evaluations, with each concept contained within a single, easy-to-read Jupyter Notebook.

## Technologies & Tools
The projects in this repository utilize a variety of data science and machine learning libraries, primarily including:
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn
* **Deep Learning:** TensorFlow / Keras 
* **Data Visualization:** Matplotlib, Seaborn

## Projects Overview

Below is a detailed overview of the notebooks available in this repository. You can click on the notebook names to view the code directly on GitHub, or use the provided badges to run them interactively in Google Colab.

### 1. Naive Bayes Implementation from Scratch
📄 **File:** [`iris_naive_bayes.ipynb`](./CA1/iris_naive_bayes.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1lSX_JccazTaMbEG9yMbDl50glIdHsRw_?usp=sharing)

In this notebook, I tackled a binary classification problem using the classic Iris dataset. The core objective was to distinguish between *versicolor* and *virginica* species based solely on petal dimensions. Instead of relying on pre-built libraries, I implemented the **Naive Bayes algorithm entirely from scratch**. The project also includes mathematical derivations in code and data visualization steps to understand the feature distributions, ultimately achieving a solid 95% accuracy and F1-score.

### 2. Logistic Regression & Regularization Analysis
📄 **File:** [`LogisticRegL2.ipynb`](./CA2/LogisticRegL2.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1TnecRoR6bDpLvVYSqI4p9QkWo7kNdXbt?usp=sharing)

This exercise emphasizes the importance of data preparation and model fine-tuning. The goal was to predict "professional drivers" based on behavioral metrics like steering and reaction time. I performed comprehensive data cleaning (handling missing values) and feature scaling using `StandardScaler`. Afterward, I trained a classification model and extensively evaluated the effects of **regularization** by tuning the lambda ($\lambda$) parameter. I also plotted decision boundaries to visually observe how the model adapts to different penalty weights.

### 3. Multiclass Classification with SVM (OvO)
📄 **File:** [`Classification_with_SVM.ipynb`](./CA2/Classification_with_SVM.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1p9LRVW3JeT7mTdDHnyFPTX2028EK_S4z?usp=sharing)

Moving beyond binary targets, this notebook explores **multiclass classification** on the full Iris dataset. I utilized Support Vector Machines (SVM) with a Linear Kernel, specifically applying the **One-vs-One (OvO)** strategy to handle multiple classes efficiently. The notebook features initial data exploration and correlation visualizations to analyze the relationships between different features before training, culminating in an ~87% accuracy along with a detailed precision-recall classification report.

### 4. Diabetes Prediction & Decision Tree Visualization
📄 **File:** [`Desicion_Tree.ipynb`](./CA2/Desicion_Tree.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1GRpMRSjEgzcVNOueagqUP5KopFxpNP4U?usp=sharing)

In this notebook, I worked on a medical diagnostic problem using the Diabetes dataset to predict the onset of diabetes based on clinical measurements. To optimize the model's performance and enhance interpretability, **the workflow includes a feature selection step where the top 2 most important features were selected** for training. I implemented a **Decision Tree Classifier** using `scikit-learn` and applied constraints like `max_depth` to prevent overfitting. A key highlight of this project is the **visualization of the decision tree structure** using `graphviz` and `matplotlib`, making the model's splitting logic highly transparent. The final performance was evaluated using accuracy, F1-score, and a comprehensive classification report.

### 5. Feature Selection for Phishing Email Detection (SFS)
📄 **File:** [`Feature_Selection.ipynb`](./CA3/Feature_Selection.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/13xSlCQuKmfIN192l7su2zOsDs8-Zv15-?usp=sharing)

This notebook focuses entirely on **dimensionality reduction and Feature Selection** techniques using a cybersecurity dataset for phishing email detection. Rather than performing the final classification, the primary objective was to evaluate and identify the most predictive features (extracting the top 2 to 5 features) to prepare the data for future predictive modeling. I utilized the Sequential Feature Selector (SFS) from `mlxtend` and, to deepen my understanding of the underlying mechanics, **implemented a Custom SFS algorithm entirely from scratch** using cross-validation. I successfully verified that my custom implementation produced the exact same optimal features as the built-in library. The project also covers essential preprocessing steps like scaling and stratified splitting to handle highly imbalanced datasets.

### 6. Gaussian Mixture Models & Anomaly Detection
📄 **File:** [`Gaussian Mixture Models.ipynb`](./CA5/Gaussian Mixture Models.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1rMEfbNdRqlkTn3dQWa5og1CW4FXJOFbF?usp=sharing)

In this notebook, I explored density estimation and clustering using **Gaussian Mixture Models (GMM)**. The exercise begins with generating synthetic anisotropic datasets. After training the GMM, I visualized the clusters along with their covariance ellipses to better understand the data distribution. Furthermore, I leveraged the trained model to calculate log-likelihoods and component responsibilities, identifying the "least likely" data points based on their scores. This perfectly demonstrates how GMMs can be practically applied for **Anomaly and Outlier Detection**.

### 7. K-Means Clustering: Data Segmentation & Image Compression
📄 **File:** [`K-Means Clustering.ipynb`](./CA5/K-Means Clustering.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1fYFlWuTft8-bdQ3AmX_1Y5zNX85paVT3?usp=sharing)

This project dives into the versatile applications of the **K-Means clustering** algorithm through two distinct tasks. In the first section, I analyzed a tabular dataset (Cars) by performing data cleaning, standardization, and segmentation. I evaluated the clustering quality and determined the optimal number of clusters ($k$) using metrics like the **Silhouette Score** and **Davies-Bouldin Score**, paired with dimensionality reduction techniques (PCA/t-SNE) for visualization. In the second part, I applied K-Means to a computer vision task: **Image Segmentation and Compression**. By clustering pixel colors and reconstructing the image for various values of $k$, I effectively reduced the image's color palette, showcasing a practical approach to image compression.

---
*(Note: More projects and detailed explanations will be added here as the repository grows.)*

## How to Use

If you want to run these notebooks locally on your machine:

1. **Clone the repository:**
```bash
   git clone https://github.com/feta-feta/Machine-Learning-Mini-Projects.git
   cd Machine-Learning-Mini-Projects
```



## Acknowledgments

While the core of these assignments was developed independently, certain baseline structures, data preprocessing steps, and boilerplate codes were adapted from various open-source tutorials, public GitHub repositories, and official library documentations (such as scikit-learn) to establish standard practices.
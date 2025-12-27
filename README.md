# 💧 Water Quality Potability - Machine Learning Analysis

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![ML](https://img.shields.io/badge/ML-Classification%20%26%20Clustering-green)
![Status](https://img.shields.io/badge/Status-Complete-success)
![License](https://img.shields.io/badge/License-MIT-yellow)

A comprehensive machine learning project analyzing water quality data to predict potability using both **supervised** (classification) and **unsupervised** (clustering) learning approaches.

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Features](#features)
- [Technologies](#technologies)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Results](#results)
- [Key Insights](#key-insights)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## 🎯 Overview

This project implements a complete machine learning pipeline to:
1. **Classify** water samples as safe or unsafe for consumption
2. **Discover patterns** in water quality through clustering analysis
3. **Compare multiple algorithms** to find the best performing models
4. **Visualize** complex relationships using dimensionality reduction techniques

### Main Objectives
- Predict water potability using 9 water quality indicators
- Identify natural groupings in water quality data
- Provide actionable insights for water quality management

## 📊 Dataset

**Source:** Water Quality Potability Dataset  
**Samples:** 100,000 water quality measurements  
**Features:** 9 numerical features + 1 target variable

### Features Description

| Feature | Description | Unit |
|---------|-------------|------|
| **ph** | pH value of water | 0-14 scale |
| **Hardness** | Capacity of water to precipitate soap | mg/L |
| **Solids** (TDS) | Total dissolved solids | ppm |
| **Chloramines** | Amount of Chloramines | ppm |
| **Sulfate** | Amount of Sulfates dissolved | mg/L |
| **Conductivity** | Electrical conductivity of water | μS/cm |
| **Organic_carbon** | Amount of organic carbon | ppm |
| **Trihalomethanes** | Amount of Trihalomethanes | μg/L |
| **Turbidity** | Measure of light emitting property | NTU |
| **Potability** | Target - Safe (1) or Not Safe (0) | Binary |

### Data Characteristics
- **Missing Values:** Present in pH, Sulfate, and Trihalomethanes (~15-20%)
- **Class Balance:** Slightly imbalanced (61% Not Safe, 39% Safe)
- **Data Quality:** No duplicates found

## ✨ Features

### Part 1: Supervised Learning (Classification)
- **Exploratory Data Analysis (EDA)**
  - Statistical summaries
  - Missing value analysis
  - Distribution plots & box plots
  - Correlation matrix & pairplot

- **Data Preprocessing**
  - Missing value imputation (median strategy)
  - Feature scaling (StandardScaler)
  - Train-test split (80-20)

- **Classification Models**
  - K-Nearest Neighbors (KNN)
  - Logistic Regression
  - Decision Tree
  - Random Forest
  - XGBoost

- **Evaluation Metrics**
  - Accuracy, Precision, Recall, F1-Score
  - ROC-AUC Score
  - Confusion Matrix
  - Feature Importance Analysis

### Part 2: Unsupervised Learning (Clustering)
- **Dimensionality Reduction**
  - PCA (Principal Component Analysis)
  - UMAP (Uniform Manifold Approximation)
  - t-SNE (t-Distributed Stochastic Neighbor Embedding)

- **Clustering Algorithms**
  - K-Means (with Elbow & Silhouette methods)
  - Hierarchical Clustering (with dendrogram)
  - Gaussian Mixture Models (GMM)

- **Cluster Analysis**
  - Cluster profiling & statistics
  - Decision Tree rule extraction
  - Cluster comparison using Silhouette scores

## 🛠 Technologies

### Core Libraries
```
Python 3.8+
numpy >= 1.21.0
pandas >= 1.3.0
scikit-learn >= 1.0.0
xgboost >= 1.5.0
```

### Visualization
```
matplotlib >= 3.4.0
seaborn >= 0.11.0
```

### Dimensionality Reduction
```
umap-learn >= 0.5.0
```

### Environment
```
jupyter >= 1.0.0
notebook >= 6.4.0
```

## 🚀 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/water-quality-ml.git
cd water-quality-ml
```

### 2. Create Virtual Environment (Optional but Recommended)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook
```bash
jupyter notebook
```

## 📖 Usage

### Local Environment
1. Open `notebooks/water_quality_analysis.ipynb`
2. Run all cells sequentially
3. Results will be displayed inline

### Google Colab
1. Open `notebooks/water_quality_analysis_colab.ipynb`
2. Upload `datasets/Watera.csv` to Colab
3. Adjust the file path in cell 4: `/content/Watera.csv`
4. Run all cells

### Quick Start Example
```python
import pandas as pd
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split

# Load data
df = pd.read_csv('datasets/Watera.csv')

# Prepare data
X = df.drop('potability', axis=1)
y = df['potability']

# Train model
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2)
model = RandomForestClassifier()
model.fit(X_train, y_train)

# Predict
accuracy = model.score(X_test, y_test)
print(f'Accuracy: {accuracy:.2%}')
```

## 📁 Project Structure

```
water-quality-ml/
│
├── README.md                          # Project documentation
├── requirements.txt                   # Python dependencies
├── .gitignore                        # Git ignore rules
│
├── datasets/                         # Data directory
│   └── Watera.csv                    # Water quality dataset
│
├── notebooks/                        # Jupyter notebooks
│   ├── water_quality_analysis.ipynb          # Main analysis (local)
│   └── water_quality_analysis_colab.ipynb    # Colab version
│
├── results/                          # Output directory
│   ├── figures/                      # Generated plots
│   ├── models/                       # Saved models
│   └── metrics/                      # Performance metrics
│
└── docs/                             # Additional documentation
    └── project_report.md             # Detailed analysis report
```

## 📈 Results

### Classification Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|-------|----------|-----------|--------|----------|---------|
| **Random Forest** | ~65% | ~66% | ~58% | ~61% | ~0.69 |
| **XGBoost** | ~64% | ~65% | ~57% | ~60% | ~0.68 |
| **Logistic Regression** | ~63% | ~64% | ~55% | ~59% | ~0.67 |
| **KNN** | ~61% | ~62% | ~53% | ~57% | ~0.65 |
| **Decision Tree** | ~58% | ~59% | ~50% | ~54% | ~0.60 |

**🏆 Best Model:** Random Forest with ~65% accuracy

### Clustering Results

- **Optimal Number of Clusters:** 3-4 clusters (based on Silhouette Score)
- **Best Clustering Method:** K-Means (Silhouette Score: ~0.28)
- **Key Pattern:** Clusters distinguished primarily by pH, Hardness, and Organic Carbon levels

### Feature Importance (Top 3)
1. **Sulfate** - 15.2%
2. **pH** - 13.8%
3. **Chloramines** - 12.5%

## 💡 Key Insights

### Classification Insights
✅ Water potability can be predicted with moderate accuracy (~65%)  
✅ Sulfate, pH, and Chloramines are the most important features  
✅ No single feature strongly determines potability (complex relationship)  
✅ Ensemble methods (Random Forest, XGBoost) outperform individual models

### Clustering Insights
✅ Water samples naturally form 3-4 distinct quality groups  
✅ Clusters show different potability distributions (useful for segmentation)  
✅ High pH and low Organic Carbon typically indicate safer water  
✅ Some clusters have >60% safe water, others <30%

### Recommendations
1. **Monitor critical features:** Sulfate, pH, and Chloramines levels
2. **Use ensemble models** for prediction in production systems
3. **Apply clustering** to identify similar water sources for efficient testing
4. **Investigate outliers** in high-risk clusters for contamination patterns

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Areas for Improvement
- Feature engineering (interaction terms, polynomial features)
- Hyperparameter tuning with GridSearchCV/RandomizedSearchCV
- Cross-validation for more robust evaluation
- Deep learning approaches (Neural Networks)
- Real-time prediction API with Flask/FastAPI
- Deployment on cloud platforms

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Contact

**Your Name**  
📧 Email: your.email@example.com  
🔗 LinkedIn: [linkedin.com/in/yourprofile](https://linkedin.com/in/yourprofile)  
💻 GitHub: [@yourusername](https://github.com/yourusername)

---

## 📚 References

- [Scikit-learn Documentation](https://scikit-learn.org/)
- [XGBoost Documentation](https://xgboost.readthedocs.io/)
- [WHO Water Quality Guidelines](https://www.who.int/water_sanitation_health/publications/gdwq4-with-add1-chapters/en/)

## ⭐ Acknowledgments

- Dataset sourced from Kaggle Water Quality Dataset
- Inspired by real-world water quality monitoring challenges
- Built as part of Machine Learning coursework - Semester 3

---

**⭐ If you found this project helpful, please give it a star!**

**📧 Questions? Feel free to open an issue or contact me directly.**

---

*Last Updated: December 2025*

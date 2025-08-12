# AI/ML Engineering Internship - DevelopersHub Corporation

This project is a part of my **AI/ML Engineering Internship** at **DevelopersHub Corporation**, Islamabad.

## Internship Details

- **Company:** DevelopersHub Corporation, Islamabad 🇵🇰
- **Internship Period:** July - August 2025

# Iris Dataset Exploration and Analysis

## Task Objective

This project provides a comprehensive exploratory data analysis (EDA) of the famous Iris dataset, a classic dataset in machine learning and statistics. The primary objectives were to:

- **Load and inspect** the Iris dataset structure and properties
- **Understand data characteristics** through summary statistics and data quality checks
- **Visualize relationships** between different features using various plotting techniques
- **Identify patterns and outliers** in the data across different iris species
- **Analyze correlations** between features to understand feature relationships
- **Provide insights** for potential machine learning classification tasks

## Dataset Used

### Dataset Overview
- **Name**: Iris Dataset (Fisher's Iris Dataset)
- **Source**: Built into seaborn library (`sns.load_dataset('iris')`)
- **Size**: 150 samples × 5 columns
- **Features**: 4 numerical features + 1 categorical target variable

### Features Description
| Feature | Type | Description | Range |
|---------|------|-------------|-------|
| `sepal_length` | float64 | Length of sepal in cm | 4.3 - 7.9 |
| `sepal_width` | float64 | Width of sepal in cm | 2.0 - 4.4 |
| `petal_length` | float64 | Length of petal in cm | 1.0 - 6.9 |
| `petal_width` | float64 | Width of petal in cm | 0.1 - 2.5 |
| `species` | object | Target variable (3 classes) | setosa, versicolor, virginica |

### Data Quality
-  **No missing values** in any column
-  **Balanced dataset** with 50 samples per species
-  **Clean data types** (4 float64, 1 object)
-  **No duplicate entries**

## Analysis Methods Applied

### 1. **Descriptive Statistics**
- Summary statistics using `pandas.describe()`
- Feature-wise statistics (mean, std, variance, range, median)
- Species-wise breakdown of measurements

### 2. **Data Visualization**
- **Scatter plots**: Feature relationships by species
- **Pair plots**: Comprehensive feature relationship matrix
- **Histograms**: Distribution analysis for each feature
- **Density plots**: Probability density functions by species
- **Box plots**: Outlier detection and quartile analysis
- **Violin plots**: Detailed distribution shape analysis
- **Correlation heatmap**: Feature correlation matrix

### 3. **Statistical Analysis**
- **Correlation analysis**: Pearson correlation coefficients
- **Outlier detection**: Interquartile Range (IQR) method
- **Distribution analysis**: Histograms and density plots

### 4. **Exploratory Techniques**
- Data structure inspection
- Feature relationship exploration
- Pattern identification across species
- Statistical significance assessment

## Key Results and Findings

### **Dataset Characteristics**
- **Perfect balance**: 50 samples per species (setosa, versicolor, virginica)
- **No data quality issues**: Clean dataset with no missing values
- **Clear feature separation**: Distinct measurement patterns across species

### **Feature Relationships**

#### **Strongest Correlations:**
1. **Petal Length vs Petal Width**: 0.963 (very strong positive)
2. **Sepal Length vs Petal Length**: 0.872 (strong positive)
3. **Sepal Length vs Petal Width**: 0.818 (strong positive)

#### **Weakest Correlations:**
- **Sepal Length vs Sepal Width**: -0.118 (very weak negative)
- **Sepal Width vs Petal measurements**: Moderate negative correlations

### **Species Distinguishing Features**

| Species | Sepal Length | Sepal Width | Petal Length | Petal Width | Key Characteristics |
|---------|-------------|-------------|--------------|-------------|-------------------|
| **Setosa** | 5.01 ± 0.35 | 3.43 ± 0.38 | 1.46 ± 0.17 | 0.25 ± 0.11 | Smallest petals, easily separable |
| **Versicolor** | 5.94 ± 0.52 | 2.77 ± 0.31 | 4.26 ± 0.47 | 1.33 ± 0.20 | Intermediate measurements |
| **Virginica** | 6.59 ± 0.64 | 2.97 ± 0.32 | 5.55 ± 0.55 | 2.03 ± 0.27 | Largest overall measurements |

### **Outlier Analysis**
- **4 outliers detected** in sepal width (indices 15, 32, 33, 60)
- **No outliers** in other features
- **Natural variation**: Outliers appear to be legitimate data points rather than errors

### **Classification Potential**
- **High separability**: Clear patterns make this dataset excellent for classification
- **Petal measurements**: Most discriminative features for species identification
- **Setosa separation**: Easily distinguishable from other species
- **Versicolor vs Virginica**: Some overlap but still separable with appropriate algorithms

## Visualization Insights

### **Key Visual Patterns:**
1. **Clear species clusters** in petal length vs petal width scatter plots
2. **Setosa separation** - completely distinct from other species
3. **Versicolor-Virginica overlap** - some overlap but still separable
4. **Normal distributions** - most features follow approximately normal distributions
5. **Correlation structure** - strong positive correlations among petal and sepal length features

## Technologies Used

- **Python 3.x**
- **pandas**: Data manipulation and analysis
- **numpy**: Numerical operations
- **matplotlib**: Basic plotting
- **seaborn**: Statistical visualizations
- **Jupyter Notebook**: Interactive development environment

## Project Structure

```
iris_dataset_exploration/
├── iris_dataset_exploration.ipynb  # Main analysis notebook
├── README.md                       # This file
└── requirements.txt               # Python dependencies (if applicable)
```

## Getting Started

1. **Clone or download** the project files
2. **Install dependencies**:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. **Open the notebook**:
   ```bash
   jupyter notebook iris_dataset_exploration.ipynb
   ```
4. **Run all cells** to reproduce the analysis

## References

- **Original Dataset**: Fisher, R.A. (1936). "The use of multiple measurements in taxonomic problems"
- **Dataset Source**: Seaborn library (`sns.load_dataset('iris')`)
- **Analysis Techniques**: Standard EDA practices in data science

---

*This analysis demonstrates the power of exploratory data analysis in understanding dataset characteristics and preparing for machine learning tasks.*

# wk7-Assignment-Data-Analysis

# 📊 Data Analysis and Visualization with Pandas & Matplotlib

## 🎯 Objective
The goal of this assignment was to:
- Load and explore a dataset using **Pandas**.
- Perform basic data analysis.
- Visualize the dataset using **Matplotlib** and **Seaborn**.

---

## 📂 Dataset
- **Dataset Used**: [Iris Dataset](https://archive.ics.uci.edu/ml/datasets/iris) 🌸  
- The dataset contains measurements of iris flowers, including:
  - Sepal length
  - Sepal width
  - Petal length
  - Petal width
  - Species (Setosa, Versicolor, Virginica)

---

## 🛠️ Steps Performed

### Task 1: Load and Explore the Dataset
- Loaded the dataset (`iris.csv`) using **pandas**.
- Displayed first few rows with `.head()`.
- Checked data types and missing values.
- Cleaned the dataset (if needed).

### Task 2: Basic Data Analysis
- Computed summary statistics using `.describe()`.
- Grouped data by species and calculated mean values.
- Observed differences across species.

### Task 3: Data Visualization
Created the following plots:
1. **Line Chart** → Trend of sepal length (first 30 samples).  
2. **Bar Chart** → Average petal length per species.  
3. **Histogram** → Distribution of sepal length.  
4. **Scatter Plot** → Sepal length vs. petal length.  

All plots were styled with **Seaborn** for better visuals.

---

## 🔍 Insights and Findings
- **Setosa** species has the smallest petal length compared to Versicolor and Virginica.  
- **Sepal length** distribution shows a normal-like shape.  
- **Scatter plot** indicates a positive correlation between sepal length and petal length.  
- **Setosa** is well-separated from the other two species, while Versicolor and Virginica overlap slightly.  

---

## 🚀 How to Access the Notebook

### Option 1: View Online (No Installation Needed ✅)
1. Go to [nbviewer](https://nbviewer.org/).  
2. Paste this repository link (after you upload):  
3. The notebook will open in your browser with all code, outputs, and visualizations.

---

### Option 2: Run Locally (Requires Python & Jupyter)
1. Clone the repository:
```bash
git clone https://github.com/your-username/iris-analysis.git
cd iris-analysis

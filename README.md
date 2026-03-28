# 🌾 Crop Recommendation Data Analysis Project

## 📖 Overview

This project focuses on analyzing agricultural data to recommend suitable crops based on soil nutrients and environmental conditions.
Using Python and data visualization techniques, the project explores how factors such as Nitrogen, Phosphorus, Potassium, temperature, humidity, pH, and rainfall influence crop selection.

## 🎯 Objectives

* Analyze crop distribution in dataset
* Study impact of soil nutrients (N, P, K)
* Understand temperature and humidity patterns
* Analyze rainfall effect on crop growth
* Identify ideal crop conditions
* Visualize relationships between variables
* Perform exploratory data analysis (EDA)
* Generate meaningful insights

## 📂 Dataset Description

| Column      | Description                |
| ----------- | -------------------------- |
| N           | Nitrogen content in soil   |
| P           | Phosphorus content in soil |
| K           | Potassium content in soil  |
| temperature | Temperature (°C)           |
| humidity    | Humidity (%)               |
| ph          | Soil pH value              |
| rainfall    | Rainfall (mm)              |
| label       | Recommended crop           |

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## 🔍 Data Analysis Workflow

1. Import required libraries
2. Load dataset using Pandas
3. Check missing values
4. Data cleaning and preprocessing
5. Exploratory Data Analysis (EDA)
6. Visualization of features
7. Interpretation of results

## 📊 Visualizations Included

* Crop distribution bar chart
* Temperature analysis line graph
* Humidity comparison chart
* Rainfall analysis graph
* Scatter plot (Temperature vs Humidity)
* Soil nutrient comparison
* Correlation heatmap

## ▶️ Sample Code

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("Crop_recommendation.csv")

plt.plot(df['temperature'])
plt.title("Temperature Analysis")
plt.show()
```

## ✅ Key Insights

* Different crops require different soil nutrients
* Temperature and humidity strongly affect crop selection
* Rainfall plays an important role in crop growth
* Balanced N, P, K improves yield
* Some crops prefer high humidity while others need dry conditions

## 📁 Project Structure

```
Crop-Recommendation-Project/
│
├── Crop_recommendation.csv
├── crop_analysis.ipynb
└── README.md
```

## 🚀 How to Run

1. Install required libraries

```
pip install pandas numpy matplotlib seaborn
```

2. Open Jupyter Notebook
3. Run all cells sequentially

## 👨‍💻 Author

Prince

## 📌 Project Type

Agricultural Data Analysis / Exploratory Data Analysis (EDA)

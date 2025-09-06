# Clustering-Analysis 

## Overview

This project addresses a specific business challenge in the automotive industry: analyzing car attributes to identify natural groupings that can inform product development, marketing strategies, and customer targeting. Using the UCI Car Evaluation dataset.
This clustering comparison provides automotive industry professionals with actionable insights that can drive strategic decisions about product features, pricing strategies, and marketing positioning based on discovered natural groupings in the marketplace.

## 📁 Project Structure

```
Clustering-Analysis/
│
├── .venv/                                # Python virtual environment
│
├── data/                                 # Dataset directory
│   └── car.data                          # Car evaluation dataset used for clustering analysis
│
├── clustering-analysis.ipynb             # Main Jupyter notebook containing all analysis, visualizations,
│                                         # and implementation of clustering algorithms
│
├── requirements.txt                      # Python package dependencies required for the project
│
└── README.md                             # Project documentation and overview (this file)
```

## 🔧 Setup and Installation Instructions

### 1. Prerequisites

- Python 3.10

### 2. Create a virtual environment and activate it

```bash
# Create a virtual environment with Python 3.10
python3.10 -m venv .venv

# Activate the virtual environment
# On macOS/Linux:
source .venv/bin/activate

# On Windows:
 .venv\Scripts\activate
```

When the virtual environment is activated, your command prompt should show the name of the environment (.venv).

### 3. Install requirements

```bash
# Install all required packages from requirements.txt
pip install -r requirements.txt
```

## 🛠️ Step-by-Step Guide

### Step 1:
Navigate to and open the `clustering-analysis.ipynb` file in the browser interface.

### Step 2:
Select the kernel corresponding to your Python 3.10 environment when prompted.

### Step 3:
Run all cells in the notebook (using the "Run All" option from the menu or Shift+Enter for each cell) and observe the outputs.

The `clustering-analysis.ipynb` notebook implements:

- **Data Preprocessing**: Cleaning and preparing the Car Evaluation dataset for clustering analysis
- **Optimal Cluster Determination**: Using the Elbow Method and Silhouette Analysis to find the optimal number of clusters
- **KMeans Clustering**: Implementation and visualization of KMeans clustering algorithm
- **Agglomerative Clustering**: Implementation and visualization of hierarchical clustering
- **Algorithm Comparison**: Detailed comparison between KMeans and Agglomerative clustering performance
- **Hyperparameter Tuning**: Exploration of different parameter settings for both clustering algorithms
- **Validation**: Methods to validate the effectiveness of the clustering solutions
- **Visualization**: Multiple visualization techniques to interpret clustering results
- **Comparison with Classification**: Analysis of how clustering performs compared to supervised classification

## 📊 Results

Our analysis reveals that while Decision Trees achieve superior predictive accuracy (82.7%) for car evaluation compared to KMeans clustering (silhouette score: 0.137), both approaches offer distinct business advantages. Decision Trees excel in customer-facing applications where clear explanation of car quality assessment is paramount, allowing sales teams to transparently communicate value propositions. Conversely, KMeans clustering provides automotive manufacturers with natural market segmentation insights that traditional classification misses, identifying unexpected feature combinations that appeal to specific customer groups. For automotive businesses balancing operational efficiency with market understanding, clustering proves more scalable for large-scale data analysis while classification delivers more immediately actionable sales intelligence. The combination of both approaches provides the most comprehensive framework for product development and marketing strategy in the competitive automotive marketplace.

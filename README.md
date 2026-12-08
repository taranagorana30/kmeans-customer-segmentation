# K-Means Customer Segmentation

## Project Overview

This project demonstrates customer segmentation using the **K-Means Clustering Algorithm**, an unsupervised machine learning algorithm.

The project groups customers based on two important features:
- Annual Income
- Spending Score

A simple Tkinter GUI is developed to run the clustering algorithm, display the dataset, and visualize customer groups using Matplotlib.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Tkinter

## Dataset

The project uses a sample dataset created directly in Python.

| Feature | Description |
|---|---|
| AnnualIncome | Customer's annual income |
| SpendingScore | Customer's spending score |

The dataset contains 15 customer records.

## Machine Learning Algorithm

**K-Means Clustering**

K-Means is an unsupervised machine learning algorithm that divides data into groups called clusters based on similarities between data points.

In this project:
- Number of clusters (K) = 3
- Algorithm = K-Means
- Random State = 42
- Number of Initializations = 10

## Project Features

1. Display the customer dataset.
2. Apply K-Means clustering.
3. Divide customers into three clusters.
4. Display clustering results.
5. Visualize customer segments using a scatter plot.
6. Interactive desktop application using Tkinter.

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/kmeans-customer-segmentation.git
```

### Step 2: Install Required Libraries

```bash
pip install pandas matplotlib scikit-learn
```

### Step 3: Run the Python File

```bash
python kmeans_tkinter.py
```

## Project Workflow

1. Create the customer dataset.
2. Convert the dataset into a Pandas DataFrame.
3. Select Annual Income and Spending Score.
4. Apply the K-Means algorithm.
5. Assign customers to clusters.
6. Display the clustering graph.

## Business Application

Customer segmentation helps businesses understand different customer groups.

For example:
- Identify customers with high income and high spending.
- Identify customers with low income and low spending.
- Create targeted marketing campaigns.
- Improve customer engagement and marketing strategies.

## Learning Outcomes

Through this project, I learned:

- Basics of unsupervised machine learning.
- How K-Means clustering works.
- How to use Scikit-learn.
- How to visualize clusters using Matplotlib.
- How to develop a simple GUI using Tkinter.

## Author

Created as a Machine Learning practice project using Python.

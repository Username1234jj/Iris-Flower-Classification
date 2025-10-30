# Iris Flower Classification

![Python](https://img.shields.io/badge/Python-3.x-blue.svg)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.x-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Dataset](https://img.shields.io/badge/Dataset-Iris-green.svg)
![Status](https://img.shields.io/badge/Status-Active-success.svg)

This project builds a machine learning model that classifies iris flowers into their species based on sepal and petal measurements. It is a simple and clear example of how supervised learning works in Python.

## Overview

The goal of this project is to use the classic Iris dataset and train a model that can predict the flower species based on four features: sepal length, sepal width, petal length, and petal width. It helps beginners understand the basic steps of data preprocessing, model training, evaluation, and prediction.

## Features

- Load and explore the Iris dataset  
- Visualize data to understand feature relationships  
- Split data into training and testing sets  
- Train classification models (K-Nearest Neighbors, Decision Tree, Support Vector Machine)  
- Evaluate model performance with accuracy and confusion matrix  
- Predict the species of new iris flowers  
- (Optional) Save the trained model for later use  

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  
- Jupyter Notebook  

## Dataset

The dataset used here is the popular **Iris dataset**, which comes with the Scikit-learn library.  
It has 150 samples with 4 features and 3 classes — Setosa, Versicolor, and Virginica.  

If you are using a CSV file, make sure it has the following columns:

```
sepal_length, sepal_width, petal_length, petal_width, species
```

You can also load it directly from Scikit-learn using:
```python
from sklearn.datasets import load_iris
```

## Project Structure

```
Iris-Flower-Classification/
│
├── iris_classification.py
├── Iris_Flower_Classification.ipynb
├── data/
│   └── iris.csv
├── requirements.txt
└── README.md
```

## Installation and Setup

1. Clone the repository  
   ```
   git clone https://github.com/Username1234jj/Iris-Flower-Classification.git
   cd Iris-Flower-Classification
   ```
2. Install all dependencies  
   ```
   pip install -r requirements.txt
   ```
3. If you have a CSV dataset, place it inside the `data/` folder.

## How to Run

**To run using the Python script:**
```
python iris_classification.py
```

**To run using Jupyter Notebook:**
```
jupyter notebook Iris_Flower_Classification.ipynb
```

Open the notebook and follow the cells step by step to train the model and make predictions.

## How It Works

1. Load the dataset  
2. Explore and visualize the data  
3. Split it into training and testing data  
4. Train models using Scikit-learn classifiers  
5. Evaluate the models using accuracy and confusion matrix  
6. Predict the species for new input data  

## Example Output

For a new input like `[5.1, 3.5, 1.4, 0.2]`, the program will predict:

```
Predicted Species: Iris-setosa
```

Example classification report:
```
              precision    recall  f1-score   support
Iris-setosa       1.00      1.00      1.00        10
Iris-versicolor   0.96      0.92      0.94        13
Iris-virginica    0.92      0.96      0.94        12
accuracy          -         -         -        35
```

## Future Improvements

- Add more classification algorithms and compare results  
- Use GridSearchCV for hyperparameter tuning  
- Add more visualizations for better data understanding  
- Build a simple Streamlit or Flask web app for live predictions  
- Deploy the model as an API or web service  

## Acknowledgements

- The original Iris dataset by **Ronald A. Fisher (1936)**  
- Scikit-learn for providing the dataset and ML tools  
- Open-source tutorials that inspired this implementation  

## License

This project is open-source and free to use for learning and educational purposes.

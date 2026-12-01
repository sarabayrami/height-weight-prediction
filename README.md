# Height and Weight Prediction

## Overview

This project uses Linear Regression to predict a person's height based on their weight.

## Dataset

- Number of records: 25,000
- Number of features: 1
- Input feature: `Weight(Pounds)`
- Target variable: `Height(Inches)`

The dataset contains height and weight measurements.

## Data Preprocessing

- Selected weight as the input feature.
- Selected height as the target variable.
- Excluded the Index column.
- Split the dataset into training and testing sets.

## Machine Learning Model

- Linear Regression

## Model Evaluation

The model was evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## Results

| Metric | Result |
|---|---:|
| R² Score | 26.06% |
| MAE | 1.32 |
| RMSE | 1.65 |

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Project Structure

```text
height-weight-prediction/
│
├── README.md
├── Untitled-dataset(1).ipynb
└── dataset.csv
```

## How to Run

1. Clone this repository.
2. Install the required libraries.
3. Make sure `dataset.csv` is in the project directory.
4. Open the notebook and run all cells.

```bash
pip install pandas scikit-learn matplotlib jupyter
```

## Author

**Sara Bayrami**

---

*This project is for educational purposes only.*

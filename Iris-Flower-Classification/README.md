# Iris Flower Classification

This beginner machine learning project predicts the species of an iris flower from sepal and petal measurements.

## Project files

- `data/iris.csv` - dataset
- `notebook/Iris_Classification.ipynb` - data loading, preprocessing, model training, and evaluation
- `requirements.txt` - Python dependencies

## Models

The notebook compares these classifiers:

- Logistic Regression
- KNN
- SVC
- Decision Tree
- Random Forest

Logistic Regression, KNN, and SVC use `StandardScaler` inside a `Pipeline`. Decision Tree and Random Forest are used without scaling.

## Model results

Using an 80/20 stratified train/test split:

| Model | Accuracy |
|---|---:|
| Random Forest | 96.67% |
| Logistic Regression | 93.33% |
| KNN | 93.33% |
| SVC | 93.33% |
| Decision Tree | 93.33% |

These results apply to the current train/test split and may vary with different splits or model settings.

## Run the notebook

From this project folder, create a virtual environment and install dependencies:

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python -m pip install jupyter
```

Start Jupyter and open `notebook/Iris_Classification.ipynb`:

```bash
jupyter notebook
```

Run all notebook cells from top to bottom.

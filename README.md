# PYTHON-AI-ML-PROJECTS

Beginner-friendly Python machine learning projects for learning data loading, preprocessing, model training, and evaluation.

## Projects

### Iris Flower Classification

The [Iris notebook](Iris-Flower-Classification/notebook/Iris_Classification.ipynb) predicts an iris species from sepal and petal measurements.

Models compared:

- Logistic Regression
- KNN
- SVC
- Decision Tree
- Random Forest

The three distance-based or margin-based models use `StandardScaler` inside a `Pipeline`. Decision Tree and Random Forest do not require feature scaling.

#### Model results

Using an 80/20 stratified train/test split:

| Model | Accuracy |
|---|---:|
| Random Forest | 96.67% |
| Logistic Regression | 93.33% |
| KNN | 93.33% |
| SVC | 93.33% |
| Decision Tree | 93.33% |

### House Price Prediction

The [House Price notebook](House-Price-Prediction/notebooks/house_price_prediction.ipynb) predicts house prices from property features. The project compares Decision Tree and Random Forest regressors.

## Setup

Python 3.9 or newer is recommended.

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r Iris-Flower-Classification\requirements.txt
python -m pip install -r House-Price-Prediction\requirements.txt
python -m pip install jupyter
```

## Run a notebook

Start Jupyter from the repository root:

```bash
jupyter notebook
```

Open either notebook from the Jupyter browser interface:

- `Iris-Flower-Classification\notebook\Iris_Classification.ipynb`
- `House-Price-Prediction\notebooks\house_price_prediction.ipynb`

For the Iris notebook, run all cells from top to bottom so that the data, split, pipelines, and model comparison are created in order.

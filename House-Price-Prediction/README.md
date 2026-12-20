# House Price Prediction

This beginner machine learning project predicts house prices using property features from `data/House Prices.csv`.

## Project files

- `data/House Prices.csv` — dataset
- `notebooks/house_price_prediction.ipynb` — data loading, model training, evaluation, and prediction

## Models

The notebook compares a Decision Tree Regressor with a Random Forest Regressor. On the current test split, Random Forest performed better:

- MAE: about $67,922
- R²: about 0.877

These results are for the current train/test split; predictions may have different errors on new data.

## Run the notebook

From this project folder, create a virtual environment and install dependencies:

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python -m pip install jupyter
```

Start Jupyter and open `notebooks/house_price_prediction.ipynb`:

```bash
jupyter notebook
```

Run all notebook cells from top to bottom.
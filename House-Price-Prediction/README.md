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

From this project folder, install the dependencies:

```bash
python -m pip install -r requirements.txt
```
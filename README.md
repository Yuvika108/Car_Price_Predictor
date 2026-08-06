# Car Price Predictor

A simple Flask web app for predicting used car prices using a linear regression model trained on the `quikr_car.csv` dataset.

## Project Structure

- `app.py` - Flask application for serving the prediction UI and endpoints.
- `train_model.py` - Data cleaning, model training, and serialization logic.
- `LinearRegressionModel.pkl` - Serialized trained model used by the Flask app.
- `quikr_car.csv` - Original dataset used for training and dropdown options.
- `templates/index.html` - Main form page for selecting car features.
- `templates/model_options.html` - Partial template for dynamic model selection.
- `Cleaned_Car_data.csv` - Cleaned dataset output (if generated separately).
- `Car_Price_Predictor.ipynb` - Notebook for exploration or experimentation.

## Features

- Select car company, model, year, fuel type, and kilometers driven.
- Dynamically updates model options based on the selected company.
- Returns a predicted selling price using a pre-trained linear regression pipeline.

## Requirements

- Python 3.8+
- Flask
- Flask-CORS
- pandas
- numpy
- scikit-learn

## Setup

1. Create a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

2. Install dependencies:

```bash
pip install flask flask-cors pandas numpy scikit-learn
```

3. Train the model (if `LinearRegressionModel.pkl` is missing or you want to retrain):

```bash
python train_model.py
```

## Run the app

```bash
python app.py
```

Then open:

```text
http://127.0.0.1:5001
```

## Notes

- `train_model.py` performs basic cleaning of `quikr_car.csv`, converts numeric fields, filters invalid values, and saves the pipeline to `LinearRegressionModel.pkl`.
- `app.py` reads the dataset to populate dropdowns and loads the serialized model for prediction.
- Port is set to `5001` by default.

## License

This project is provided as-is for learning and experimentation.

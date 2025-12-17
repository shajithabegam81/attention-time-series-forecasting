# Attention-based Time Series Forecasting

## About this Project
This project was done as part of an advanced time series forecasting assignment.  
The goal was to understand how attention mechanisms can improve the performance of an LSTM model when predicting future values from past time steps.

Instead of using a real-world dataset, a synthetic time series was generated so that the entire pipeline could be controlled and clearly explained.

---

## What I Tried to Do
I worked on three main things:

1. Generate a non-stationary time series with trend and noise  
2. Build a basic LSTM model as a baseline  
3. Improve the baseline using an attention-based LSTM and compare both models  

The focus of this project is not just accuracy, but also understanding *where* the model is paying attention while making predictions.

---

## Dataset
- The dataset is **synthetically generated** using NumPy  
- Total length: around **5000+ time steps**
- Contains:
  - A trend component
  - Random noise
- This approach avoids data leakage and makes the experiment reproducible

---

## Models Used

### Baseline LSTM
- Uses only the final hidden state of the LSTM
- Serves as a reference model
- Helps in understanding how much improvement attention provides

### Attention-based LSTM
- Applies attention over all LSTM time steps
- Learns which past values are more important
- Produces both predictions and attention weights

---

## Evaluation Metrics
To compare both models, the following metrics were used:

- **RMSE (Root Mean Squared Error)**  
  Measures how far predictions are from actual values.  
  Larger errors are penalized more.

- **MAE (Mean Absolute Error)**  
  Shows the average absolute difference between prediction and actual value.

- **MAPE (Mean Absolute Percentage Error)**  
  Helps understand the prediction error in percentage terms.

Using multiple metrics gives a clearer picture of model performance instead of relying on a single value.

---

## Results and Observations
- The attention-based LSTM performed better than the baseline LSTM on most metrics
- Attention weights showed that the model focused more on recent but relevant past time steps
- This indicates that attention helps the model make more informed predictions

---

## Files and Structure
- `notebooks/` – step-by-step implementation
- `outputs/plots/` – generated plots (attention visualization)
- `report/` – detailed project report (PDF)

---

## Final Note
This project helped me understand how attention mechanisms work in sequence models and how they improve interpretability in time series forecasting.

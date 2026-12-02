# GrassYield — Forecasting timothy grass yield

This repository contains the Python notebooks for Amila Haputhanthri’s 2024 MSc in Data Science at the Norwegian University of Life Sciences (NMBU). The project asks how weather and parentage can help predict timothy dry matter yield under changing climate conditions.

## From weather records to yield predictions

| Stage | Notebooks | What the code does |
|---|---|---|
| Weather preparation | [0.1](./0.1%20WeatherPreprocess-NIBIO-GDD%26Precipitation.ipynb), [0.2](./0.2%20WeatherPreprocess-YR-GDD%26Precipitation.ipynb) | Process NIBIO and YR weather records into growing degree day and precipitation files. |
| Exploratory analysis | [1.0](./1.0%20Descriptive%20analysis%20of%20grass%2C%20temperature%20%26%20precipitation.ipynb) | Bring trial yields and weather summaries together to explore the data before modelling. |
| LSTM grid search | [2.0](./2.0%20Grid_Search_LSTM_Model_Temp.ipynb), [2.1](./2.1%20Grid_Search_LSTM_Model_Temp%2CPrecipitation.ipynb), [2.2](./2.2%20Grid_Search_LSTM_Model_Temp%2CPrecipitation%26Phenotype.ipynb) | Frame observations as sequences, vary training settings such as epochs and batch size, and score model configurations. |
| Evaluate selected configurations | [3.0](./3.0%20Best_LSTM_Model_Temp.ipynb), [3.1](./3.1%20Best_LSTM_Model_Temp%2CPrecipitation.ipynb), [3.2](./3.2%20Best_LSTM_Model_Temp%2CPrecipitation%26Phenotype.ipynb) | Fit and evaluate the selected configuration for each input set. |
| Train and save models | [4.0](./4.0%20Train_Best_LSTM_Model_Temp.ipynb), [4.1](./4.1%20Train_Best_LSTM_Model_Temp%2CPrecipitation.ipynb), [4.2](./4.2%20Train_Best_LSTM_Model_Temp%2CPrecipitation%26Phenotype.ipynb) | Train the three model variants and save Keras model files. |
| Scenario prediction | [5.0](./5.0%20Predict%20the%20phenotype%20based%20grass%20yield.ipynb) | Load processed 2030 inputs and a trained model, predict yield, and export summaries by parent, parental combination, and location. |

Within stages 2 through 4, the suffix identifies the input set. **.0** uses temperature-derived features, **.1** adds precipitation, and **.2** includes phenotype-related information such as parentage. To follow one experiment across the repository, read **2.2 → 3.2 → 4.2**.

## Reproducing the workflow

The notebooks reference external trial and weather files using relative paths. To run them, place the inputs and model files at the paths specified in each notebook and check capitalisation: the code uses both `Data` and `data`.

The prediction notebook loads `lstm_TemPerPheLoc_model.h5`. Notebook 4.2 saves `lstm_TemPerPhe_model.h5`. Reproducing the scenario predictions therefore requires the location-aware model expected by notebook 5.0 and its matching feature layout.

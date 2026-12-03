# AGU2026Abstract

**A Web-Based Solar Forecasting Tool for Near-Real-Time Irradiance Prediction**

  Solar photovoltaic output depends strongly on clouds and atmospheric conditions, making short-term forecasting a major challenge for solar energy use. This project explores an approach for estimating surface solar irradiance in near real time using satellite cloud observations and meteorological data. The goal is to combine remotely sensed and weather information with machine learning to improve forecasts of solar energy potential.
The system uses data such as cloud cover, temperature, humidity, wind, pressure, aerosol loading, and solar angle to build a feature-rich dataset for forecasting. Satellite observations are used to identify different cloud regimes, helping the model distinguish between clear skies, thin cloud, overcast conditions, and severe weather. These features provide additional context about the atmosphere and improve the model’s ability to estimate how much sunlight reaches the surface.

  Long Short-Term Memory (LSTM) networks are used for short-term nowcasts, while tree-based models such as Random Forest and XGBoost are used for longer-range forecasts. Model performance is evaluated using ground-based irradiance observations and metrics such as root-mean-square error, mean absolute error, and coefficient of determination. The results are displayed on an interactive web map that shows forecast irradiance and solar conditions across a designated area in a way that is easy to understand.
  
  By combining satellite data, weather data, machine learning, and an accessible website, this project aims to improve solar forecasting and support better management of solar energy collection. Through online mapping, the results of the analysis will be presented to the public in an effective and user-friendly manner.
  


Welcome to the Salmon_Forecast_Example wiki!

Core functionality of forecasting package to be developed:
1) Automated pulling of public fish counts (response variables) and covariates from the internet 
2) Pre-processing and formatting of data pulled from the web and those input by user.   
   a. Template for user-input response and covariate data (e.g. https://psc1.shinyapps.io/ForecastR/ )?  
3) Fitting models of fish abundance and making one-year-ahead forecasts  
   a. Several different functional forms of models.  
4) Model evaluation  
   a. Retrospective evaluation of performance in one-year-ahead forecasts.  
   b. Quick evaluation of covariates by AICc to winnow the number of covariates to include in models to be evaluated based on retrospective one-year-ahead forecast performance.  
5) Model averaging (see [Dormann et al. 2018](https://esajournals.onlinelibrary.wiley.com/doi/abs/10.1002/ecm.1309) for review of topic although they do not include a time series example.).  
   a. Stacking  
   b. Others?  
6) Reporting of results  
   a. Forecasts and prediction intervals.  
   b. Provide some intuition of covariate relationships and predictive power of model features (e.g., autocorrelation).  

📊 Built an End-to-End Marketing Mix Model (MMM) in Python | 104 Weeks of Sony TV Data

Recently, I built an MMM using 104 weeks of Sony TV data, covering TV, Print, Radio and Internet GRPs.

The journey included:

Data preprocessing, missing-value, duplicate & outlier checks
Demand trend and seasonality analysis
Base-variable selection using correlation and multicollinearity checks
Log transformation of Demand
Adstock & saturation transformations for media variables
Linear regression with diagnostics including R², Adjusted R², p-values, VIF, Durbin-Watson and Actual vs Predicted
Media contribution and ROI calculation for each channel

The model achieved an R² of ~95%. Some media coefficients showed negative relationships; since this was a frequentist linear regression MMM, we did not impose coefficient constraints, unlike approaches such as constrained Bayesian MMM.

A great hands-on experience taking MMM from raw data → modeling → diagnostics → media ROI.

Built using Python | Google Colab | Jupyter Notebook

#MMM #MarketingMixModeling #MarketingAnalytics #Python #MediaMeasurement #Adstock #ROI #DataAnalytics

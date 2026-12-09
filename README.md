# Sales Forecasting Lab

Compares four forecasting methods (seasonal naive, moving average, Holt-Winters, regression with weekday and yearly terms) on a holdout period, with prediction intervals and measured coverage.

**Live demo:** https://YOUR-GITHUB-USERNAME.github.io/sales-forecasting-lab/  *(works after you enable GitHub Pages, see below)*

## What it shows
- 1,095 days of synthetic daily sales with trend, weekly and yearly seasonality, promotions and noise
- Regression model: 4.4% MAPE on a 56-day holdout vs 7.4% for the seasonal naive baseline (about 40% lower error)
- 95% prediction band with measured coverage, so calibration is visible, not assumed

> **Data note:** the data is synthetic, generated in the browser with a fixed random seed, so every number is reproducible. This project demonstrates the method, not results from a real company.

## How it works
- Holt-Winters parameters tuned by grid search on training data only
- Regression solved with the normal equations (trend, 6 weekday dummies, 2 yearly Fourier pairs)
- Metrics: MAE, RMSE, MAPE, bias, interval coverage

## Run it locally
It is a single self-contained file with no build step and no dependencies. Open `index.html` in any modern browser.

## Host it free with GitHub Pages
Repository **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**. After a minute the demo is live at the link above.

## Tech
Plain HTML, CSS and JavaScript. Charts are drawn on canvas. Topics: time-series, forecasting, holt-winters, regression, javascript, data-science.

## Author
YOUR NAME · [LinkedIn](https://www.linkedin.com/in/your-handle) · [Portfolio](https://your-portfolio-url)

Licensed under the MIT License.

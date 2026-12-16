# Alban Derue

MEng student at CentraleSupélec (Université Paris-Saclay), 2025–2029. I work at the intersection of **quantitative finance, statistics and machine learning**, with a focus on small, noisy datasets and honest out-of-sample evaluation.

Coursework: advanced probability and statistics, time series and agent-based models in finance, statistical analysis of financial markets, machine learning, data-driven control.

## Projects

### Agent-based modelling of financial markets: [abm-market-calibration](https://github.com/albanderue/abm-market-calibration)
One-week group project (team of 5), June 2026.
- Calibrated a 6-parameter agent-based market model (modified Chiarella) with the Generalized Method of Moments and DIRECT optimisation.
- Replaced the simulations with a neural-network surrogate (over 200x faster) and a PINN fit.
- Classified NFT traders (trend-following, mean-reverting, neutral) from return autocorrelations and ranked the strategies by P&L.
- Backtested a rolling calibrate-and-predict strategy on S&P 500 daily data (2010–2026, with transaction costs): hit ratio 0.499. A signal-to-noise sweep shows why the edge vanishes at realistic noise levels.

### AI project for the ASNR: fission gas release prediction ([method repository](https://github.com/albanderue/asnr-projet-ia-prediction))
CentraleSupélec AI project track, since October 2025.
- Predicting fission gas release in nuclear fuel from about 200 incomplete experiments.
- Benchmarked imputation methods (including KNN), then a PLS regression baseline and neural networks tuned by a genetic algorithm.
- The data is confidential: the repository shows my part of the method (exploration, PCA, stratified split, cross-validation, Ridge, SVR tuned with Optuna) on a synthetic dataset.

### AI project for the AP-HP: neonatal survival prediction
CentraleSupélec AI project track.
- Built survival-prediction models for newborns: Random Forest, Gradient Boosting, SVM and logistic regression.
- Fixed a data leakage with nested cross-validation, selected models with the Brier score, explained them with SHAP.
- No public repository: the data is confidential.

### Flashloan platform, SUI hackathon (48 hours, November 2025)
Built the full React frontend of an arbitrage platform across two decentralised exchanges using borrowed liquidity. [Repository](https://github.com/Niv9-lang/SUI-x-ESILV-Hackathon---FlashLoanProject)

## Technical skills

Python (NumPy, pandas, scikit-learn, PyTorch) · SQL · Git · Optuna · Jupyter · Excel / VBA

## Beyond code

Project Manager and Business Developer at **Junior CentraleSupélec**, a student-run consulting firm: 20+ engagements delivered, including a €20k geospatial AI platform led end to end for a startup (team of two developers, single point of contact for the client).

# Archived thesis results

Extracted from the saved outputs of `notebooks/TFBSv2.ipynb` (blob `457d2ea4fc842cdcb97eb6930fc4b9d606e8a69b`), final unified Chapter 7 run, zero-based cell 12. These are historical **derived results**, not original market quotes or the original CSV files.

- `summary_final.csv`: 40 displayed rows, all 10 assets and four maturity categories. Matches the thesis table at published precision.
- `expiry_final.csv`: 88 displayed expiry rows, with asset-level alpha joined from the corresponding final run log. Contains all columns required by the five final figure functions, not all 24 columns of the original expiry table.
- `asset_parameters.csv`: spot prices and final/coarse alpha from the final run logs.

Displayed RMSE and improvement values are rounded to six decimal places; other fields retain displayed precision. Original strike-level option quotes, full precision results, and original pickle files are not included in this archive. These files permit figure reconstruction at displayed precision, not independent recalibration. No values were estimated to fill missing market data.

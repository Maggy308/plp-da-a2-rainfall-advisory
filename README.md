# PLP Data Analysis Assignment 2: Rainfall Advisory

- This project cleans monthly rainfall readings for five counties, documents Machakos imputations, and uses NumPy arrays, masks and axis operations to compare rainfall patterns.
- Install the dependency with `pip install -r requirements.txt`, open `rainfall_analysis.ipynb`, and run every cell from top to bottom; the notebook writes the five-county `rainfall_summary.csv` using Python's `csv` module.
- The assignment's screening rule flags months with at least 100 mm as potential planting windows, but planting decisions must also use local forecasts, soil moisture, crop requirements and agricultural extension advice.

## Data and interpretation

The notebook uses the five-county monthly rainfall values included in this assignment project. The repository does not provide a station, observation year or source citation, so the values should be treated as assignment data rather than verified climatological records. Machakos has two invalid entries, imputed using the rounded median of its ten valid monthly readings.

## Project files

- `rainfall_analysis.ipynb` — cleaning, NumPy analysis, advisory, data-quality notes and CSV export.
- `rainfall_summary.csv` — one summary record for each of the five counties.
- `requirements.txt` — Python dependency list.

## Reproducibility

Use Python 3 with NumPy installed. Restart the notebook kernel and run all cells in order before submission so the displayed outputs correspond to the committed code.

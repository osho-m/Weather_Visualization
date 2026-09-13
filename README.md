# Weather visualization

Open [Weather_Visualisation.ipynb](Weather_Visualisation.ipynb) to see how the notebook imports city weather observations into SQLite and plots them with Matplotlib, Seaborn and Plotly.

## Running locally

```bash
python -m pip install jupyterlab pandas matplotlib seaborn plotly ipywidgets
jupyter lab Weather_Visualisation.ipynb
```

The CSV files are missing from this checkout. Before running the import cells, check each `save_as_sql` call against your local filenames. The weather tables use `city_attributes.csv`, `humidity.csv`, `pressure.csv`, `temperature.csv`, `weather_description.csv`, `wind_direction.csv` and `wind_speed.csv`. The US tornado analysis also reads `USA_Historical_Tornado.csv` and `USA_CityCoordinates.csv`.

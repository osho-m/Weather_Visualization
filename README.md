# Weather visualization

Open [Weather_Visualisation.ipynb](Weather_Visualisation.ipynb) to see how the notebook imports city weather observations into SQLite and plots them with Matplotlib, Seaborn and Plotly.

## Running locally

```bash
python -m pip install jupyterlab pandas matplotlib seaborn plotly ipywidgets
jupyter lab Weather_Visualisation.ipynb
```

The CSV files are missing from this checkout. Before running the import cells, check each `save_as_sql` call against your local filenames. The weather tables use `city_attributes.csv`, `humidity.csv`, `pressure.csv`, `temperature.csv`, `weather_description.csv`, `wind_direction.csv` and `wind_speed.csv`. The US tornado analysis also reads `USA_Historical_Tornado.csv` and `USA_CityCoordinates.csv`.

**Before running all cells**, check for a file named `weather_data` in the kernel's working directory. The setup cell deletes it. See [how to keep a previous database and verify the import](docs/sqlite-import.md).

## Explore the plots

- For a humidity and temperature scatter plot, call `parameter_relation('Portland', 'humidity', 'temperature')`. The default first variable is misspelled as `humdity`.
- The Portland time series uses `asfreq` to select individual readings. For monthly means, replace the plotting line in `years_plot` with `city_parameter.resample('MS').mean().plot()`.
- If the map stays on 1950, follow the [tornado dropdown fix](docs/tornado-map.md).

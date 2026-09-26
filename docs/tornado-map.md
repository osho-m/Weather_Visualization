# Change the year on the tornado map

The first map displays 1950. The dropdown handler tries to recover a year from the widget's printed representation. Earlier SQL cells also assign text to `str`, which can make the handler fail with `'str' object is not callable`.

In `on_change`, replace the lines that compute `input_val` and read `Tor_df` with the following code, keeping the rest of the plotting function intact.

```python
    input_val = f"{int(change['new']):04d}"
    Tor_df = pd.read_sql_query(
        'SELECT st, len, "start lat", "start lon", "fin lat", "fin lon" '
        'FROM USA_Historical_Tornado WHERE Yr = ?',
        conn,
        params=(int(input_val),),
    )
```

Replace the final registration with `m.observe(on_change, names="value")` so only a selection change triggers the query. Rerun the widget cell to create a fresh dropdown, then select a different year and check the title.

Each square marks a starting location. Its colour reflects path length, and the scale resets to the longest path in the selected year. Compare the colour bar values when switching years.

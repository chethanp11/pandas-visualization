# Visualizing data with pandas

Which chart helps you see a distribution, a trend or a relationship? This [Jupyter notebook](build/quick-data-visualization-pandas-inbuilt-plots.ipynb) explores those questions using the plotting methods built into pandas.

| Question | Charts to compare |
| --- | --- |
| How are values distributed? | Histogram, box plot and density curve |
| How do the parts add up? | Area and stacked bar charts |
| How does a series change over time? | Line chart |
| Where do observations cluster? | Scatter and hexbin plots |

## Run the notebook

1. Open the notebook with Jupyter, pandas, NumPy, Matplotlib, seaborn and SciPy installed.
2. If the kernel starts in `build/`, replace `os.chdir("../input/")` with `os.chdir("../data/")`. The files [df1](data/df1) and [df2](data/df2) are CSVs without filename extensions.
3. Run the cells in order. If your pandas version rejects `x=df1.index`, use `df1["B"].plot.line()` to plot against the index.

Try changing the `gridsize` in the hexbin example. Smaller cells reveal local detail, while larger cells make broad clusters easier to spot.

# SatyArt

**One Line. Beautiful Charts.**

SatyArt styles existing Python charts while preserving their data, labels and interactivity. It runs locally with bundled fonts and zero mandatory dependencies.

[![PyPI](https://img.shields.io/pypi/v/satyart?color=193E32)](https://pypi.org/project/satyart/)
[![Python versions](https://img.shields.io/pypi/pyversions/satyart?color=193E32)](https://github.com/satyearth/package-satyart/blob/main/pyproject.toml)
[![MIT License](https://img.shields.io/github/license/satyearth/package-satyart?color=193E32)](https://github.com/satyearth/package-satyart/blob/main/LICENSE)
[![CI](https://github.com/satyearth/package-satyart/actions/workflows/ci.yml/badge.svg)](https://github.com/satyearth/package-satyart/actions/workflows/ci.yml)

## Install

```bash
pip install satyart
```

Use Python 3.9?3.14 with your preferred plotting library. For all supported libraries, use `pip install "satyart[all]"`.

## Style a chart

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/satyearth/package-satyart/blob/main/examples/satyart.ipynb)

Create a chart first. Import SatyArt and choose one call. The first three use the active Matplotlib figure. The last three use a chart you named `fig`.

```python
import satyart

satyart.beautify()
satyart.beautify(style="normal")
satyart.beautify(style="premium")

satyart.beautify(target=fig)
satyart.beautify(target=fig, style="normal")
satyart.beautify(target=fig, style="premium")
```

Both styles are completely free. **Normal** (Botanical Terracotta) is the default. **Premium** (Premium Editorial) pairs Lora headings with Inter text.

![Before and Normal](https://raw.githubusercontent.com/satyearth/package-satyart/main/examples/output/comparisons/before_vs_normal_master9.png)
![Before and Premium](https://raw.githubusercontent.com/satyearth/package-satyart/main/examples/output/comparisons/before_vs_premium_master9.png)

[Compare Normal and Premium side by side](https://raw.githubusercontent.com/satyearth/package-satyart/main/examples/output/comparisons/normal_vs_premium_master9.png)

## Compatibility

Matplotlib, Seaborn, Pandas, Plotly, Plotly Express, Altair, Bokeh, PyECharts, Plotnine, HoloViews, hvPlot, Polars, GeoPandas, NetworkX, Yellowbrick and Missingno.

Style Matplotlib figures before display, in the same notebook cell. For other backends, pass the chart explicitly. Keep the returned chart for declarative libraries. Save with your plotting library.

[API reference](https://github.com/satyearth/package-satyart/blob/main/docs/API.md) ? [Compatibility](https://github.com/satyearth/package-satyart/blob/main/docs/COMPATIBILITY.md) ? [MIT license](https://github.com/satyearth/package-satyart/blob/main/LICENSE) ? Developed by [Satyarth Ranjan](https://github.com/satyearth)

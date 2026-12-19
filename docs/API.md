# SatyArt API Reference

**Version** `1.0.1`

SatyArt has one public functional API:

```python
import satyart

satyart.beautify(target=None, style="normal")
```

The package also exposes `satyart.__version__`.

## `satyart.beautify`

Applies `"normal"` (Botanical Terracotta) or `"premium"` (Premium Editorial) to an existing chart.

### Parameters

| Parameter | Default | Description |
|---|---|---|
| `target` | `None` | Existing chart, figure, axes, grid, or visualization object. When omitted, SatyArt detects the active open Matplotlib figure. |
| `style` | `"normal"` | `"normal"` or `"premium"`. Invalid values raise `InvalidStyleError`. |

### First chart

Install with `pip install "satyart[matplotlib]"`. In notebooks, create and style the figure in one cell. Displaying it can close it.

```python
import matplotlib.pyplot as plt
import satyart

fig, ax = plt.subplots()
ax.bar(["Jan", "Feb", "Mar"], [120, 180, 150])
satyart.beautify()
fig.savefig("chart.png", dpi=300)
plt.show()
```

For a self-contained Plotly page, use `fig.write_html("chart.html", include_plotlyjs=True)` after styling.

### Supported forms

```python
satyart.beautify()
satyart.beautify(style="normal")
satyart.beautify(style="premium")
satyart.beautify(target=fig)
satyart.beautify(target=fig, style="normal")
satyart.beautify(target=fig, style="premium")
```

Positional arguments are supported:

```python
satyart.beautify(fig)
satyart.beautify(fig, "premium")
```

### Return value

Imperative backends update and return the target. Declarative backends can return a new chart or reuse an already styled object. Always keep the result.

```python
chart = satyart.beautify(chart, style="premium")
```

### Behavior

- Call `beautify` again after editing chart elements. Repeated calls refresh the styling and direct labels.
- Normal and Premium can be switched on the same chart.
- Chart data, axis scales, labels, chart type, semantic colors, and interactivity remain intact.
- Core import is dependency-free and performs no global Matplotlib configuration.
- Run beautify before closing a Matplotlib figure.
- Save with the plotting library's native method before display.

### How styling works

SatyArt validates the style, resolves open pyplot figures and selects an adapter from the target's type hierarchy. Adapters implement `can_handle(target)` and `beautify(target, style="normal")`. See [backend targets and limitations](COMPATIBILITY.md).

Matplotlib groups axes by figure and replaces generated labels, tracks and obsolete colorbars. It registers bundled fonts lazily. Declarative adapters replace SatyArt options while preserving user settings and hooks. Weak identity tracking supports unhashable Plotnine objects. SatyArt leaves IPython settings unchanged.

## Exceptions

All exceptions inherit from `SatyArtError`:

- `NoActiveChartError`: no active open Matplotlib figure or an explicitly closed figure.
- `EmptyChartError`: target has no axes or renderable chart.
- `UnsupportedChartError`: target is not supported.
- `InvalidStyleError`: style is not `"normal"` or `"premium"`.

Errors raised by a plotting library can also propagate to the caller.

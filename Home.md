<h1>SangerTraces documentation</h1>

<p>SangerTraces is the package that allows to visualize the contents of the <code>ab1</code> files. It comes with 9 pre-made color schemes. The Hydrophobicity, HelixPropensity, StrandPropensity, TurnPropensity and BurriedIndex color schemes were reused from https://github.com/moshi4/pyMSAviz. <a href = "https://github.com/moshi4/pyMSAviz">pyMSAviz</a> package.</p>

<h3>Installation</h3>

```bash
pip install SangerTraces
```

<h3>Usage</h3>

```python
# import the package
from sangertraces import SangerTrace
# use the SangerTrace class to create the trace object
trace = SangerTrace("B_reverse.ab1", start = 10, end = 100, wrap_length = 80,
                        translate = ["FR1", "FR2", "FR3", "FR2_rev", "FR3_rev", "FR2_rev", "FR1_rev"],
                        color_scheme="BuriedIndex")
# call the plot_ab1_trace function to create PIL image figure
fig2 = trace.plot_ab1_trace()
# save the figure
fig2.save("Test1.png")
```
<h3>Parameters of the SangerTrace class</h3>

<h1>SangerTraces documentation</h1>

<p>SangerTraces is the package that allows to visualize the contents of the <code>ab1</code> files. It comes with 9 pre-made color schemes. The Hydrophobicity, HelixPropensity, StrandPropensity, TurnPropensity and BurriedIndex color schemes were reused from https://github.com/moshi4/pyMSAviz. <a href = "https://github.com/moshi4/pyMSAviz">pyMSAviz</a> package.</p>

<h3>Installation</h3>

```bash
pip install SangerTraces
```

<h3>Usage</h3>
<h4>Simple usage case</h4>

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
<ul><li>filename (str, required) — Path to the AB1 file to visualize.</li>
<li>start (int, optional) — Start position for visualization (nucleotide number). Must be the positive integer. If invalid value is provided defaults to 1</li>
<li>end (int, optional) — End position for visualization. Must be the positive integer. Defaults to full sequence length if invalid value is provided</li>
<li>wrap_length (int, optional) — Number of bases to display per row. Defaults displaying the entire sequence on one row if not provided or invalid value is provided. <strong>It is advised to use the warp length 60 - 120 for better readability.</strong></li>

<li>translate (list or str, optional) — Translation frames for the sequence. If not provided no translation is shown. 
 Accepts a list from 'FR1', 'FR2', 'FR3', 'FR1_rev', 'FR2_rev', 'FR3_rev'. Alternatively accepts the string 'forward' (shows all forward frames) or 'reverse' (shows all reverse frames). View example below: 

<p>Using the <code>reverse</code> keyword. <code>forward</code> can be used in the same way.</p>

```python
from sangertraces import SangerTrace

trace = SangerTrace("B_reverse.ab1", start= 2, end = 350, wrap_length= 80,
                    color_scheme="Simple", translate="reverse")
fig = trace.plot_ab1_trace()
# save the figure
fig.save("Test2.png")
```

<p>Using the list of values e.g <code>['FR1', 'FR2', 'FR3', 'FR1_rev', 'FR2_rev']</code></p>

```python
from sangertraces import SangerTrace

trace = SangerTrace("B_reverse.ab1", start= 2, end = 350, wrap_length= 80,
                    color_scheme="Simple", translate=['FR1', 'FR2', 'FR3', 'FR1_rev', 'FR2_rev'])
fig = trace.plot_ab1_trace()
fig.save("Test2.png")
```
</li>


<li>color_scheme (str, optional) — Color scheme for nucleotide traces and translated protein. Available options: 'Nazgul', 'Simple', 'ColorBlind', 'Geneious-like', 'Hydrophobicity', 'HelixPropensity', 'StrandPropensity', 'TurnPropensity', 'BuriedIndex'. Default value is ColorBlind.
<p>The images below show how each color scheme looks like</p>
<p>BuriedIndex</p>
<img src = "https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/BuriedIndex.png" alt = "BuriedIndex">
<p>ColorBlind</p>
<img src = "https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/ColorBlind.png" alt = "ColorBlind">
<p>Geneious-like</p>
<img src = "https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/Geneious-like.png" alt = "Geneious-like">
<p>HelixPropensity</p>
<img src = "https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/HelixPropensity.png" alt = "HelixPropensity">
<p>Nazgul</p>
<img src = "https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/Nazgul.png" alt = "Nazgul">
<p>Hydrophobicity</p>
<img src = "https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/Hydrophobicity.png" alt = "Hydrophobicity">
<p>Simple</p>
<img src = "https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/Simple.png" alt = "Simple">
<p>StrandPropensity</p>
<img src = "https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/StrandPropensity.png" alt = "StrandPropensity">
<p>TurnPropensity</p>
<img src = "https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/TurnPropensity.png" alt = "TurnPropensity">
</li>

<li>show_calls (bool, optional) — Whether to display base call letters below traces. Default is True, change to False to disable </li>
<li>show_quality (bool, optional) — Whether to display Phred quality scores as bars. Default is True, change to False to disable </li>
</ul>

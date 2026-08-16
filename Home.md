<h1>SangerTraces Documentation</h1>

<p>SangerTraces is a package that allows users to visualize the contents of <code>ab1</code> files. It comes with nine pre-made color schemes. The Hydrophobicity, HelixPropensity, StrandPropensity, TurnPropensity, and BuriedIndex color schemes were adapted from the <a href="https://github.com/moshi4/pyMSAviz">pyMSAviz</a> package.</p>

<h3>Installation</h3>

```bash
pip install SangerTraces
```

<h3>Usage</h3>

<h4>Simple Usage</h4>

```python
# Import the package
from sangertraces import SangerTrace

# Use the SangerTrace class to create the trace object
trace = SangerTrace(
    "B_reverse.ab1",
    start=10,
    end=100,
    wrap_length=80,
    translate=["FR1", "FR2", "FR3", "FR1_rev", "FR2_rev", "FR3_rev"],
    color_scheme="BuriedIndex"
)

# Call the plot_ab1_trace function to create a PIL image
fig2 = trace.plot_ab1_trace()

# Save the figure
fig2.save("Test1.png")
```

<h3>Parameters of the <code>SangerTrace</code> Class</h3>

<ul>
<li><strong>filename</strong> (str, required) — Path to the AB1 file to visualize.</li>

<li><strong>start</strong> (int, optional) — Start position for visualization (nucleotide number). Must be a positive integer. If an invalid value is provided, it defaults to 1.</li>

<li><strong>end</strong> (int, optional) — End position for visualization. Must be a positive integer. If an invalid value is provided, it defaults to the full sequence length.</li>

<li><strong>wrap_length</strong> (int, optional) — Number of bases to display per row. If not provided or an invalid value is provided, the entire sequence is displayed on one row. <strong>A wrap length of 60–120 is recommended for better readability.</strong></li>

<li>
<strong>translate</strong> (list or str, optional) — Translation frames for the sequence. If not provided, no translation is shown.

Accepts a list containing any of the following values: <code>'FR1'</code>, <code>'FR2'</code>, <code>'FR3'</code>, <code>'FR1_rev'</code>, <code>'FR2_rev'</code>, and <code>'FR3_rev'</code>.

Alternatively, it accepts the string <code>'forward'</code> (shows all forward frames) or <code>'reverse'</code> (shows all reverse frames).

<p>Using the <code>reverse</code> keyword. <code>forward</code> can be used in the same way.</p>

```python
from sangertraces import SangerTrace

trace = SangerTrace(
    "B_reverse.ab1",
    start=2,
    end=350,
    wrap_length=80,
    color_scheme="Simple",
    translate="reverse"
)

fig = trace.plot_ab1_trace()

# Save the figure
fig.save("Test2.png")
```

<p>Using a list of values, e.g., <code>['FR1', 'FR2', 'FR3', 'FR1_rev', 'FR2_rev']</code>:</p>

```python
from sangertraces import SangerTrace

trace = SangerTrace(
    "B_reverse.ab1",
    start=2,
    end=350,
    wrap_length=80,
    color_scheme="Simple",
    translate=["FR1", "FR2", "FR3", "FR1_rev", "FR2_rev"]
)

fig = trace.plot_ab1_trace()
fig.save("Test2.png")
```

</li>

<li>
<strong>color_scheme</strong> (str, optional) — Color scheme for nucleotide traces and translated proteins. Available options: <code>'Nazgul'</code>, <code>'Simple'</code>, <code>'ColorBlind'</code>, <code>'Geneious-like'</code>, <code>'Hydrophobicity'</code>, <code>'HelixPropensity'</code>, <code>'StrandPropensity'</code>, <code>'TurnPropensity'</code>, and <code>'BuriedIndex'</code>. The default value is <code>'ColorBlind'</code>.

<p>The images below show how each color scheme looks:</p>

<p>BuriedIndex</p>
<img src="https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/BuriedIndex.png" alt="BuriedIndex">

<p>ColorBlind</p>
<img src="https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/ColorBlind.png" alt="ColorBlind">

<p>Geneious-like</p>
<img src="https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/Geneious-like.png" alt="Geneious-like">

<p>HelixPropensity</p>
<img src="https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/HelixPropensity.png" alt="HelixPropensity">

<p>Nazgul</p>
<img src="https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/Nazgul.png" alt="Nazgul">

<p>Hydrophobicity</p>
<img src="https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/Hydrophobicity.png" alt="Hydrophobicity">

<p>Simple</p>
<img src="https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/Simple.png" alt="Simple">

<p>StrandPropensity</p>
<img src="https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/StrandPropensity.png" alt="StrandPropensity">

<p>TurnPropensity</p>
<img src="https://github.com/anasgri/SangerTraces/blob/main/wiki_pictures/TurnPropensity.png" alt="TurnPropensity">
</li>

<li><strong>show_calls</strong> (bool, optional) — Whether to display base-call letters below the traces. The default is <code>True</code>. Set to <code>False</code> to disable.</li>

<li><strong>show_quality</strong> (bool, optional) — Whether to display Phred quality scores as bars. The default is <code>True</code>. Set to <code>False</code> to disable.</li>
<li><strong>plot_title</strong> (str, optional) — plot title.</li>
</ul>

<h3>Contributing or contacting author</h3>
<p><a href="mailto:gricenkoanastasija@yahoo.com">gricenkoanastasija@yahoo.com</a></p>
<br/>
<p>If you find the package useful go to https://github.com/anasgri/SangerTraces and 🌟 star it</p>
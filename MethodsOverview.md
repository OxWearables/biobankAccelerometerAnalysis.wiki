<h3>Methods Overview</h3>
Interpreted levels of physical activity can vary, as many approaches can be taken to extract summary physical activity information from raw accelerometer data. To minimise error and bias, it is therefore critical to make considered processing decisions based on peer-reviewed published evidence.

![Accelerometer data processing overview](http://users.fmrib.ox.ac.uk/~adoherty/accProcessingOverview.png)

<br><br><br>
<h4>Data Preparation</h4>

<br><br>
<h5>Interpolate axes sampling to 100Hz</h5>
Dan/Nils to enter some text

<br><br>
<h5>Highlight interrupts, and invalid values</h5>
Dan/Nils to enter some text 

<br><br>
<h5>Auto calibration</h5>
Dan/Nils/Vincent to enter some text

<br><br><br>
<h4>Vector Magnitude Processing</h4>
One can either compute the sum or average of the vector magnitude of all included acceleration readings to construct an overall motion score as a proxy of physical activity[1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html),[7](http://www.ncbi.nlm.nih.gov/pubmed/18091006). As this measure is continuous, and requires no threshold selections, it may be the most appropriate covariate measure of physical activity in UK Biobank.

<br><br>
<h5>Convert x/y/z axes to vector magnitude</h5>
Most studies extract the Euclidean norm (vector magnitude) of the x/y/z axes values minus 1g [1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html),[2](http://www.ncbi.nlm.nih.gov/pubmed/21088628). However subtle differences exist, where some studies truncate negative values to zero[1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html), while others consider all negative and positive accelerations by using the absolute value[2](http://www.ncbi.nlm.nih.gov/pubmed/21088628).

<br><br>
<h5>Filter signal</h5>
Some studies use the raw data in its original form[2](http://www.ncbi.nlm.nih.gov/pubmed/21088628), while others apply band-pass filters such as fourth order Butterworth filters with a 15 Hz cut-off[1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html),[3](http://www.ncbi.nlm.nih.gov/pubmed/23604069).

<br><br><br>
<h4>Physical Activity Analysis</h4>

<br><br>
<h5>Epoch generation</h5>

<br><br>
<h5>Detect nonWear</h5>
To our knowledge only one wrist-worn non-wear time algorithm has been published, which identifies non-wear instances with a standard deviation of less than 13.0 mg (1 mg = 0.00981 m/s2) for at least two out of the three axes, or if the value range for at least two out of the three axes was less than 50 mg, with a minimum episode duration of 60 minutes[1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html),[4](http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0022922)

<br><br>
<h5>Construct average day (diurnally adjusted)</h5>
Some studies combine multiple days into an ‘average’ day[1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html), specifically averaging first/last days when more than 2 weekend days or more than five week days exist.

<br><br><br>
<h4> Summary Physical Activity Variable</h4>

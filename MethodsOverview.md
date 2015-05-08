<h3>Methods Overview</h3>
Interpreted levels of physical activity can vary, as many approaches can be taken to extract summary physical activity information from raw accelerometer data. To minimise error and bias, it is therefore critical to make considered processing decisions based on peer-reviewed published evidence.

![Accelerometer data processing overview](http://users.fmrib.ox.ac.uk/~adoherty/accProcessingOverviewDec2014.png)

<br><br>
<h4>Data Preparation</h4>
This stage of the process accepts a raw accelerometer file, interpolates it to the intended sample frequency (100Hz in the case of UK Biobank), performs automated calibration of the x/y/z axes, and writes a new cleaned output file in .wav format. The first three wav channels correspond to x/y/z scaled between -8g and 8g. Invalid entries are marked zero across all three channels. The fourth channel contains the temperature readings (positive entries between 0 and 100) and light readings (negative entries between 0 and 1000). The position along the channel indicates when these were sampled.

<br>
<h5>Calibration</h5>


<br>
<h5>Resampling</h5>


<br><br>
<h4>Vector Magnitude Processing</h4>


<br><br>
<h4>Physical Activity Analysis</h4>

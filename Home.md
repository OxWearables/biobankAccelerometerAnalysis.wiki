We are developing a software tool to extract meaningful health information from large accelerometer datasets, answering key questions such as how much time is spent in sleep, sedentary behaviour, and physical activity.


<h3>Background</h3>
For further information on the importance of physical activity, why accelerometers may be helpful to measure it, and the challenges in doing so, [please click here](background)


<h3>Usage</h3>
To extract a summary of movement (average sample vector magnitude) and (non)wear time from raw Axivity .cwa accelerometer files:

```
python ActivitySummaryFromEpochs.py [input_file.CWA] [options]
python ActivitySummaryFromEpochs.py p001.cwa
```
[Click here for a sample .CWA file.](http://users.fmrib.ox.ac.uk/~adoherty/p001.cwa)<br>
For detailed information on processing options, [please click here](usage)


<h3>Installation</h3>
Dependancies include: matlab, java, and python (numpy and pandas).
```
javac *.java
```

For detailed information on installing this software, [please click here](installation)


<h3>Data processing overview</h3>
We are using a combination of published methods to extract meaningful health information from accelerometer data. For detailed information on our choice of methods, [please click here](methodsOverview)

![Accelerometer data processing overview](http://users.fmrib.ox.ac.uk/~adoherty/accProcessingOverviewDec2014.png)


<h6>Licence</h6>
This project is released under a [BSD 2-Clause Licence](http://opensource.org/licenses/BSD-2-Clause) (see LICENCE file)

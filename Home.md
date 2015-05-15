We are developing a software tool to extract meaningful health information from large accelerometer datasets, answering key questions such as how much time is spent in sleep, sedentary behaviour, and physical activity.


<h3>Usage</h3>
To extract a summary of movement (average sample vector magnitude) and (non)wear time from raw Axivity .cwa accelerometer files:

```
python ActivitySummary.py [input_file.CWA] [options]
python ActivitySummary.py sample.cwa
```
[Click here for a sample .CWA file.](http://users.fmrib.ox.ac.uk/~adoherty/sample.cwa). The output will look like:
```
timestamp [input_file.CWA], [summary physical activity score], [start time] - [end time], [wear time], [non wear time]
2015-05-15 09:45:27 sample.cwa, 33.44 mg, 2014-05-07 13:29:50 - 2014-05-13 09:50:25, 8357 mins wear, 62     mins nonWear
```
For detailed information on processing options, [please click here](1. Usage)


<h3>Installation</h3>
Dependancies include: matlab, java, and python (numpy and pandas).
```
javac *.java
```

For detailed information on installing this software, [please click here](2. Installation)


<h3>Data processing overview</h3>
We are using a combination of published methods to extract meaningful health information from accelerometer data. For detailed information on our choice of methods, [please click here](3. Methods Overview)

![Accelerometer data processing overview](http://users.fmrib.ox.ac.uk/~adoherty/accProcessingOverviewDec2014.png)


<h6>Licence</h6>
This project is released under a [BSD 2-Clause Licence](http://opensource.org/licenses/BSD-2-Clause) (see LICENCE file)

We are developing a software tool to extract meaningful health information from large accelerometer datasets, answering key questions such as how much time is spent in sleep, sedentary behaviour, and physical activity.


<h3>Background</h3>
[Please click here for further information on the importance of physical activity, why accelerometers may be helpful to measure it, and the challenges in doing so](background)


<h3>Usage</h3>
To extract a summary of movement (average sample sumVectorMagnitude) and (non)wear time from raw GENEActiv/Axivity .bin/.CWA accelerometer files:

```
python biobankActivityMonitor.py [input_file.CWA] [options]
python biobankActivityMonitor.py p001.cwa
```

Options include:
 - Folder to write epoch summaries
 - Folder to write nonWear summaries
 - Filtering on/off
 - Autocalibration on/off + parameter settings
 - Diurnal adjustment on/off
 - Days to remove from analysis


<h3>Installation</h3>
Details of installation (e.g. via pip).


<h3>Data processing overview</h3>
We are using a combination of published methods to extract meaningful health information from accelerometer data. For more information, please refer to our wiki.


<h6>Licence</h6>
This project is released under a BSD Licence (see LICENCE)


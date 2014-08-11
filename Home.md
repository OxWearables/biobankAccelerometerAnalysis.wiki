We are developing a software tool to extract meaningful health information from large accelerometer datasets, answering key questions such as how much time is spent in sleep, sedentary behaviour, and physical activity.


<h3>Background</h3>
[Background](background)
Physical activity is a key health behaviour associated with a range of chronic diseases and premature mortality worldwide [1](http://www.sciencedirect.com/science/article/pii/S0140673612610319). One of the aims of UK Biobank is to provide new insights on population physical activity behaviour through collecting millions of raw accelerometer readings from each of its 100,000 participants. Accelerometers are free from bias associated with self-report such as social desirability, recall and comprehension difficulties [2](http://www.biomedcentral.com/content/pdf/1479-5868-8-44.pdf), [3](http://extranet.nuorisuomi.fi/download/attachments/3245041/The+Physical+Activity+Patterns+of+of+European+youth+with+reference+methods+of+assessment.pdf).

However, the accelerometer data in UK Biobank is currently not cleaned or prepared for health researchers. Therefore, an expert working group has been invited to help extract meaningful health information from this dataset.

Our software will allow non-specialists worldwide to benefit from the information currently locked within the accelerometer data of large health studies e.g. UK Biobank are asking 100,000 people to wear wrist-worn accelerometers for 1 week each, and will then monitor their health for the rest of their lives.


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


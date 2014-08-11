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
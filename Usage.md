<h3>Usage</h3>
To extract a summary of movement (average sample vector magnitude) and (non)wear time from raw GENEActiv/Axivity .bin/.CWA accelerometer files:

```
python ActivitySummaryFromEpochs.py [input_file.CWA] [options]
python ActivitySummaryFromEpochs.py p001.cwa
```

Options include:
<br>Specifying matlab path
```
python ActivitySummaryFromEpochs.py p001.cwa matlab:/usr/local/matlab/R2014a/bin/matlab
```

 - Folder to write epoch summaries
 - Folder to write nonWear summaries
 - Filtering on/off
 - Autocalibration on/off + parameter settings
 - Diurnal adjustment on/off
 - Days to remove from analysis
<h3>Usage</h3>
To extract a summary of movement (average sample vector magnitude) and (non)wear time from raw Axivity .CWA accelerometer files:

```
python ActivitySummaryFromEpochs.py [input_file.CWA] [options]
python ActivitySummaryFromEpochs.py p001.cwa
```

[Click here for a sample .CWA file.](http://users.fmrib.ox.ac.uk/~adoherty/p001.cwa)<br>

Options include:
 - Specifying matlab path
```
python ActivitySummaryFromEpochs.py p001.cwa matlab:/usr/local/matlab/R2014a/bin/matlab
```

 - Folder to write epoch summaries
 - Folder to write nonWear summaries
 - Filtering on/off
 - Autocalibration on/off + parameter settings
 - Diurnal adjustment on/off
 - Days to remove from analysis


<h4>Matlab implementation for reading, interpolating and calibrating CWA files</h4>
In the folder matlab you can find code for the first step of the [accelerometer data processing pipeline](http://users.fmrib.ox.ac.uk/~adoherty/accProcessingOverview.png). Most parameters are currently hard-coded at for improved speed. On a typical .CWA file this script should run within ~100 seconds, although that may depend on the speed of your machine. You can either run the code from the matlab shell or invoke MATLAB from the command line (e.g. in linux, mac os x). 

In MATLAB, change to the matlab directory of this repository and run:
```
D = readInterpolateCalibrate('/path/to/CWA-DATA.CWA','/path/to/output.wav');
```

From the command line you can do the same (changing the paths according to your MATLAB installation):
```
/Applications/MATLAB_R2014a.app/bin/matlab -nosplash -nodisplay -r "readInterpolateCalibrate('/path/to/CWA-DATA.CWA','/path/to/output.wav');exit;"
```
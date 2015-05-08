While the accelerometer is setup to record data at 100Hz, the actual sample rate can fluctuate between 94-104Hz. Thus we resample the recorded data to the intended 100Hz sample rate. We apply a simple linear resampling method on the data, which produces equivalent output to quadratic and cubic resampling methods. Note that such interrogation would not be possible using GENEActiv or Actigraph accelerometers that use proprietary methods.

<br>
<h5>Highlight interrupts, and invalid values</h5>
Clipped values are flagged when readings beyond the sensor’s dynamic range of +-8g are recorded before and after calibration. We also log data recording errors and ‘interrupts’ where participants may have tried to plug their accelerometer device into a computer.
```java
//line 44 AxivityAx3Epochs.java
int range = 8;
...
//line 336 AxivityAx3Epochs.java
//check if any clipping present, use ==range as it's clipped here
if(x<=-range || x>=range || y<=-range || y>=range || z<=-range || z>=range){
    clipsCounter[0] += 1;
    isClipped = true;
}

//update values to software calibrated values
x = swIntercept[0] + x*swSlope[0] + mcTemp*tempCoef[0];
y = swIntercept[1] + y*swSlope[1] + mcTemp*tempCoef[1];
z = swIntercept[2] + z*swSlope[2] + mcTemp*tempCoef[2];
//check if any new clipping has happened
//find crossing of range threshold so use < rather than ==
if(x<-range || x>range || y<-range || y>range || z<-range || z>range){
    if (!isClipped)
        clipsCounter[1] += 1;
    //drag post calibration clipped values back to range limit
    if (x<-range || (isClipped && x<0))
        x = -range;
    else if (x>range || (isClipped && x>0))
        x = range;
    if (y<-range || (isClipped && y<0))
        y = -range;
    else if (y>range || (isClipped && y>0))
        y = range;
    if (z<-range || (isClipped && z<0))
        z = -range;
    else if (z>range || (isClipped && z>0))
        z = range;
}
```
```java
//line 382 AxivityAx3Epochs.java
//see if values have been abnormally stuck this epoch
double stuckVal = 1.5;
if (xStd==0 && (xMean<-stuckVal || xMean>stuckVal))
    errCounter[0] += 1;
if (yStd==0 && (yMean<-stuckVal || yMean>stuckVal))
    errCounter[0] += 1;
if (zStd==0 && (zMean<-stuckVal || zMean>stuckVal))
    errCounter[0] += 1;
```
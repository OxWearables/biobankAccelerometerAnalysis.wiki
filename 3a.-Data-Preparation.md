<h5>Calibration</h5>
Inter-device acceleration readings can differ under the same conditions, thus making calibration of device data critical. Accelerometers are usually calibrated as part of the manufacturing process under non-movement conditions, but this procedure can be cumbersome in large studies requiring many devices. Therefore we use the software calibration procedure described by [Van Hees and colleagues](http://jap.physiology.org/content/early/2014/07/31/japplphysiol.00421.2014). We first find 10 second stationary episodes in data, where all three axes have a standard deviation of less than 13.0 mg. Then an iterative closest point fitting process is used to regress the vector magnitude output to a unit gravity sphere. Note that we use an ordinary least squares linear regression, rather than weighted linear regression as we found there to be no difference in error across 1000 individuals (see supplement 1). If insufficient data is available to conduct calibration for a given participant (using criteria specified by [Van Hees and colleagues](http://jap.physiology.org/content/early/2014/07/31/japplphysiol.00421.2014)), we use the calibration coefficients from the previous participant who had worn the same device.

```python
#line 89, ActivitySummary.py
commandArgs = ["java", "-XX:ParallelGCThreads=1", javaEpochProcess,
        rawFile, "outputFile:" + stationaryFile, "verbose:" + str(verbose),
        "filter:true", "getStationaryBouts:true", "epochPeriod:10",
        "stationaryStd:0.013"]
```
```java
//line 400 AxivityAx3Epochs.java
if(!getStationaryBouts || (xStd<staticStd && yStd<staticStd && zStd<staticStd)) {
    writeLine(epochWriter, epochSummary);        
}
```
```python
#line 375 - ActivitySummary.py
def getCalibrationCoefs(staticBoutsFile):
    """
    Get axes offset/gain/temp calibration coefficients through linear regression
    of stationary episodes
    """
    #learning/research parameters
    maxIter = 1000
    minIterImprovement = 0.0001 #0.1mg
    #use python NUMPY framework to store stationary episodes from epoch file
    stationaryPoints = np.loadtxt(open(staticBoutsFile,"rb"),delimiter=",",skiprows=1,usecols=(2,3,4,11))
    axesVals = stationaryPoints[:,[0,1,2]]
    tempVals = stationaryPoints[:,[3]]
    meanTemp = np.mean(tempVals)
    tempVals = np.copy(tempVals-meanTemp)
    #store information on spread of stationary points
    xMin, yMin, zMin = np.amin(axesVals, axis=0)
    xMax, yMax, zMax = np.amax(axesVals, axis=0)
    #initialise intercept/slope variables to assume no error initially present
    intercept = np.array([0.0, 0.0, 0.0])
    slope = np.array([1.0, 1.0, 1.0])
    tempCoef = np.array([0.0, 0.0, 0.0])
    #variables to support model fitting
    initError = float("inf")
    prevError = float("inf")
    bestError = float("inf")
    bestIntercept = np.copy(intercept)
    bestSlope = np.copy(slope)
    bestTemp = np.copy(tempCoef)
    #record initial uncalibrated error
    curr = intercept + (np.copy(axesVals) * slope) + (np.copy(tempVals) * tempCoef)
    target = curr / np.sqrt(np.sum(np.square(curr), axis=1))[:,None]
    initError = np.sqrt(np.mean(np.square(curr-target))) #root mean square error
    #iterate through linear model fitting
    for i in range(1, maxIter):
        #iterate through each axis, refitting its intercept/slope vals
        for a in range(0,3):
            x = np.concatenate([curr[:,[a]], tempVals], axis=1)
            x = sm.add_constant(x, prepend=True) #add bias/intercept term
            y = target[:,a]
            newI, newS, newT = sm.OLS(y,x).fit().params
            #update values as part of iterative closest point fitting process
            #refer to wiki as there is quite a bit of math behind next 3 lines
            intercept[a] = newI + (intercept[a] * newS)
            slope[a] = newS * slope[a]
            tempCoef[a] = newT + (tempCoef[a] * newS)
        #update vals (and targed) based on new intercept/slope/temp coeffs
        curr = intercept + (np.copy(axesVals) * slope) + (np.copy(tempVals) * tempCoef)
        target = curr / np.sqrt(np.sum(np.square(curr), axis=1))[:,None]
        rms = np.sqrt(np.mean(np.square(curr-target))) #root mean square error
        #assess iterative error convergence
        improvement = (bestError-rms)/bestError
        prevError=rms
        if rms < bestError:
            bestIntercept = np.copy(intercept)
            bestSlope = np.copy(slope)
            bestTemp = np.copy(tempCoef)
            bestError = rms
        if improvement < minIterImprovement:
            break #break if not largely converged
    return bestIntercept, bestSlope, bestTemp, meanTemp, initError, bestError, xMin, xMax, yMin, yMax, zMin, zMax, len(axesVals)
```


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
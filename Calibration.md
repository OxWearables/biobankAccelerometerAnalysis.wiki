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
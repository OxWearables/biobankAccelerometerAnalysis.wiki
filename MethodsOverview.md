<h3>Methods Overview</h3>
Interpreted levels of physical activity can vary, as many approaches can be taken to extract summary physical activity information from raw accelerometer data. To minimise error and bias, it is therefore critical to make considered processing decisions based on peer-reviewed published evidence.

![Accelerometer data processing overview](http://users.fmrib.ox.ac.uk/~adoherty/accProcessingOverviewDec2014.png)

<br><br>
<h4>Data Preparation</h4>
This stage of the process accepts a raw accelerometer file, interpolates it to the intended sample frequency (100Hz in the case of UK Biobank), performs automated calibration of the x/y/z axes, and writes a new cleaned output file in .wav format. The first three wav channels correspond to x/y/z scaled between -8g and 8g. Invalid entries are marked zero across all three channels. The fourth channel contains the temperature readings (positive entries between 0 and 100) and light readings (negative entries between 0 and 1000). The position along the channel indicates when these were sampled.

<br>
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

<br>
<h5>Resampling</h5>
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

<br><br>
<h4>Vector Magnitude Processing</h4>
We compute the average sample vector magnitude of all included acceleration readings to construct an overall motion score as a proxy of physical activity [1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html). As this measure is continuous, and requires no threshold selections, it may be the most appropriate summary measure of physical activity in UK Biobank.

Other approaches in literature have computed the sum vector magnitude across all samples in an epoch [7](http://www.ncbi.nlm.nih.gov/pubmed/18091006). Such an approach is dependant on the sample rate though.

<br>
<h5>Convert x/y/z axes to vector magnitude</h5>
We extract the the euclidean norm (vector magnitude) of the x/y/z axes values

```java
//line 468, AxivityAx3Epochs.java
private static double getVectorMagnitude(double x, double y, double z) {
    return Math.sqrt(x*x + y*y + z*z);
}
```

<br>
<h5>Gravity and noise removal</h5>
We remove gravity and machine noise using a fourth order Butterworth band pass filter with 0.2Hz and 20Hz cut offs. This filter is applied to the vector magnitude scores, rather than the individual axes, due to more precise identification of arm swinging and rotations. No significant difference was found on the final outcome variable when investigating other alternative approaches, such as removing one gravitational unit from the vector magnitude13, or using different high pass and low pass parameters (see supplement).

```java
//line 35 AxivityAx3Epochs.java
BandpassFilter filter = new BandpassFilter(0.20, 20, 100);
...
//line 419 AxivityAx3Epochs.java
epochAvgVMVals.add(getVectorMagnitude(x,y,z));
...
//line 364 AxivityAx3Epochs.java
filter.filter(epochAvgVmVals);
```

<br>
<h5>Negative values</h5>
We extract the absolute filtered vector magnitude values to represent total sensor movement as a proxy for physical activity.

```java
//line 368, AxivityAx3Epochs.java
//take abs( filtered(avgVm) ). Must be done after filtering
abs(epochAvgVmVals);
```

```java
//line 472, AxivityAx3Epochs.java
private static void abs(List<Double> vals) {
    for(int c=0; c<vals.size(); c++) {
        vals.set(c, Math.abs(vals.get(c)));
    }
}
```

Other approaches in literature have truncated negative values (of the x/y/z axes values minus 1g) to zero [1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html).

<br><br>
<h4>Physical Activity Analysis</h4>

<br>
<h5>Epoch generation</h5>
We combine the raw data into 5 second epochs for summary data analysis, maintaining the average vector magnitude value over the epoch.
```python
#line 92, ActivitySummary.py
epochSec = 5
...
#line 98
commandArgs = ["java", "-XX:ParallelGCThreads=1", javaEpochProcess,
        rawFile, "outputFile:" + epochFile, "verbose:" + str(verbose),
        "filter:true", "xIntercept:" + str(calOff[0]),
        "yIntercept:" + str(calOff[1]), "zIntercept:" + str(calOff[2]),
        "xSlope:" + str(calSlope[0]), "ySlope:" + str(calSlope[1]),
        "zSlope:" + str(calSlope[2]), "xTemp:" + str(calTemp[0]),
        "yTemp:" + str(calTemp[1]), "zTemp:" + str(calTemp[2]),
        "meanTemp:" + str(meanTemp), epochPeriodStr]
```
```java
//line 361, AxivityAx3Epochs.java
currentPeriod = (int) ((blockTime.getTimeInMillis() -
        epochStartTime.getTimeInMillis())/1000);
if (currentPeriod >= epochPeriod) {
...
//line 370, AxivityAx3Epochs.java
//calculate epoch summary values
avgVm = mean(epochAvgVmVals);
xMean = mean(xVals);
yMean = mean(yVals);
zMean = mean(zVals);
xRange = range(xVals);
yRange = range(yVals);
zRange = range(zVals);
xStd = std(xVals, xMean);
yStd = std(yVals, yMean);
zStd = std(zVals, zMean);

//write summary values to file
epochSummary = timeFormat.format(epochStartTime.getTime());
epochSummary += "," + avgVm;
epochSummary += "," + xMean + "," + yMean + "," + zMean;
epochSummary += "," + xRange + "," + yRange + "," + zRange;
epochSummary += "," + xStd + "," + yStd + "," + zStd;
epochSummary += "," + temperature + "," + xVals.size();
epochSummary += "," + errCounter[0];
epochSummary += "," + clipsCounter[0] + "," + clipsCounter[1];
if(!getStationaryBouts || 
        (xStd<staticStd && yStd<staticStd && zStd<staticStd)) {
    writeLine(epochWriter, epochSummary);        
}
```

<br>
<h5>Detect nonWear</h5>
We use the same criteria to identify stationary 10 second episodes as described in the calibration procedure. Valid nonwear episodes are then identified as consecutive stationary episodes occurring for at least 60 minutes7,15.

```python
#line 185, ActivitySummary.py
if seekingNewEpisode:          
    #check if each axis has a stdev of less than <maxStd>
    nonWearStart = [] #bool list on whether each axes meets start criteria
    nonWearStart.append(isNonWearStart(xQ, maxStd, graceMaxFreq))
    nonWearStart.append(isNonWearStart(yQ, maxStd, graceMaxFreq))
    nonWearStart.append(isNonWearStart(zQ, maxStd, graceMaxFreq))
    #it's a new nonwear episode if >=2/3 axes satisfy start episode criteria
    # and also if the proposed start time occurs after prev episode end-time
    if sum(nonWearStart) >=2 and (len(episodeList) == 0 or timesQ[0] > episodeList[-1].endTime):
        newEpisode = behaviourEpisode(behavType)
        newEpisode.startTime = timesQ[0]
```

```python
#line 261, behaviourEpisode.py
def isEpisodeStart(valsQ, minCount, maxCount, 
                        graceMaxFreq, graceMinCount, graceMaxCount):
    if valsQ[0] >= minCount and valsQ[0] <= maxCount:
        num_episode_items = 1
        numGrace = 0
        numInvalid = 0
        #now count episode, grace, & invalid candidate items in remaining queue items
        for instance_value in list(valsQ)[1:]:
            if instance_value >= minCount and instance_value <= maxCount:
                num_episode_items += 1
            elif instance_value >= graceMinCount and instance_value <= graceMaxCount:
                numGrace += 1
            else: 
                numInvalid += 1
            #check to see if item is no longer a candidate activity start time
            if numInvalid > 0 or numGrace > graceMaxFreq:
                    break
        #check if current item is a candidate episode start time
        if numInvalid == 0 and numGrace <= graceMaxFreq:
            return True
    #Value isn't an episode start time if we get here
    return False       
```

<br>
<h5>Weartime weighting</h5>
When participant data is not complete, patterns of wear can have an effect on the summary variable16. For example, the average vector magnitude will be higher if the device does not record sleep at night versus activity during the day. Similar to the Pelotas cohort15, we impute invalid data segments by the average of similar time-of-day data points (one minute granularity) on different days of the measurement.

```python
#line 193, ActivitySummary.py
#use python PANDAS framework to read in and store epochs
e = pd.read_csv(epochFile, index_col=dateColumn, parse_dates=True,
            header=headerSize)
...
#line 211
#diurnal adjustment: construct average 1440 minute day
avgDay = e['avgVm'].groupby([e.index.hour, e.index.minute]).mean()
```

<br><br>
<h4> Summary Physical Activity Variable</h4>
We construct a physical activity outcome variable by averaging all values from the weartime weighted day. To represent how often each individual spends in various categories of physical activity intensity, we generate an empirical cumulative distribution function from all available 5 second epochs17.

```python
#line 251, ActivitySummary.py
return avgDay.mean()
...
#line 214, ActivitySummary.py
#calculate empirical cumulative distribution function of vector magnitudes
ecdf = sm.distributions.ECDF(e['avgVm'])
#1mg categories from 1-100mg
x, step = np.linspace(0.001, .100, 100, retstep=True)
ecdfLow = ecdf(x)
#10mg categories from 110mg to 1g 
x, step = np.linspace(.110, 1.0, 90, retstep=True)
ecdfMid = ecdf(x)
#100mg categories from 1g to 3g
x, step = np.linspace(1.1, 3.0, 20, retstep=True)
ecdfHigh = ecdf(x)
```

<br>
<h5>Time series file</h5>
To generate simple a csv time series file for each participant. This will provide researchers with a simple to interrogate dataset, without the need for expertise in processing large complex raw data files.
```python
#line 226, ActivitySummary.py
#write time series file
#replace null (i.e. nonWear) avgVm vals with mean avgVm from same time in other days
e['hour'] = e.index.hour
e['minute'] = e.index.minute
ts = e.join(e.groupby(('hour','minute'))['avgVm'].mean(), on=['hour','minute'], rsuffix='_imputed')
ts['vm'] = ts['avgVm'].fillna(ts['avgVm_imputed'])
#convert 'vm' to mg units, and highlight any imputed values
ts['vmFinal'] = ts['vm'] * 1000
ts['imputed'] = np.isnan(ts['avgVm']).replace({True:'1',False:''}) #highlighted as 1 or <blank>
#prepare time series header
tsHead = 'acceleration (mg) - '
tsHead += ts.index.min().strftime('%Y-%m-%d %H:%M:%S') + ' - '
tsHead += ts.index.max().strftime('%Y-%m-%d %H:%M:%S') + ' - '
tsHead += 'sampleRate = ' + str(epochSec) + ' seconds'
ts[['vmFinal','imputed']].to_csv(tsFile, float_format='%.1f',index=False,header=[tsHead,'imputed'])
```
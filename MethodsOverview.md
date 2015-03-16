<h3>Methods Overview</h3>
Interpreted levels of physical activity can vary, as many approaches can be taken to extract summary physical activity information from raw accelerometer data. To minimise error and bias, it is therefore critical to make considered processing decisions based on peer-reviewed published evidence.

![Accelerometer data processing overview](http://users.fmrib.ox.ac.uk/~adoherty/accProcessingOverviewDec2014.png)

<br><br>
<h4>Data Preparation</h4>
This stage of the process accepts a raw accelerometer file, interpolates it to the intended sample frequency (100Hz in the case of UK Biobank), performs automated calibration of the x/y/z axes, and writes a new cleaned output file in .wav format. The first three wav channels correspond to x/y/z scaled between -8g and 8g. Invalid entries are marked zero across all three channels. The fourth channel contains the temperature readings (positive entries between 0 and 100) and light readings (negative entries between 0 and 1000). The position along the channel indicates when these were sampled.

<br>
<h5>Interpolate axes sampling to 100Hz</h5>
Dan/Nils to enter some text

<br>
<h5>Highlight interrupts, and invalid values</h5>
Dan/Nils to enter some text 

<br>
<h5>Auto calibration</h5>
Nils/Dan to enter some text, with reference to [Van Hees auto-calibration paper](http://jap.physiology.org/content/early/2014/07/31/japplphysiol.00421.2014) ... highlight old+new clipped values ... [For visual reference, this figure provides an overview of the effect of auto-calibrating raw accelereomter data](https://raw.githubusercontent.com/aidendoherty/biobankAcceleromerAnalysis/master/calibrationExample.png?token=8385742__eyJzY29wZSI6IlJhd0Jsb2I6YWlkZW5kb2hlcnR5L2Jpb2JhbmtBY2NlbGVyb21lckFuYWx5c2lzL21hc3Rlci9jYWxpYnJhdGlvbkV4YW1wbGUucG5nIiwiZXhwaXJlcyI6MTQxMjYwNzc2OX0%3D--847aa1b349575011d90c5e75fe8470713033ec37)

<br><br>
<h4>Vector Magnitude Processing</h4>
We compute the average sample vector magnitude of all included acceleration readings to construct an overall motion score as a proxy of physical activity [1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html). As this measure is continuous, and requires no threshold selections, it may be the most appropriate covariate measure of physical activity in UK Biobank.

Other approaches in literature have computed the sum vector magnitude across all samples in an epoch [7](http://www.ncbi.nlm.nih.gov/pubmed/18091006). Such an approach is dependant on the sample rate though, as a dataset sampled at 100Hz wold have a sum vector magnitude value twice that sampled at 50Hz.

<br>
<h5>Convert x/y/z axes to vector magnitude</h5>
We extract the the euclidean norm (vector magnitude) of the x/y/z axes values minus 1g [2](http://www.ncbi.nlm.nih.gov/pubmed/21088628), [1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html).

```java
private static double getVectorMagnitude(double x, double y, double z) {
    return Math.sqrt(x*x + y*y + z*z)-1;
}
```

<br>
<h5>Filter signal</h5>
We apply a fourth order Butterworth filter with 0.2 Hz and 20 Hz cut-offs [1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html), [3](http://www.ncbi.nlm.nih.gov/pubmed/23604069). This is applied to each epoch, but uses a convolution filter, so is therefore the same as if filtered over all the readings in the dataset i.e. there is no hard cut-off at epoch boundaries.

```java
BandpassFilter filter = new BandpassFilter(0.20, 20, 100);
...
epochAvgVMVals.add(getVectorMagnitude(x,y,z));
...
filter.filter(epochAvgVmVals);
```

Other approaches in literature do not apply filtering, and instead use the raw data in its original form [2](http://www.ncbi.nlm.nih.gov/pubmed/21088628).

<br>
<h5>Select movement score</h5>
We extract the absolute value of the filtered euclidean norm vector magnitude values [2] (http://www.ncbi.nlm.nih.gov/pubmed/21088628).

```java
//take abs( filtered(AvgVm-1) ). Must be done after filtering
abs(epochAvgVmVals);
```

```java
private static void abs(List<Double> vals) {
    for(int c=0; c<vals.size(); c++) {
        vals.set(c, Math.abs(vals.get(c)));
    }
}
```

Other approaches in literature have truncated negative values (of the x/y/z axes values minus 1g) to zero [1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html). <b>Such an approach ignores x% of useable data.</b>

<br><br>
<h4>Physical Activity Analysis</h4>

<br>
<h5>Epoch generation</h5>


```java
for (int s=0 ; s<epochBuf.length ; s+=bytesPerFrame) {
    //If valid, record x/y/z vals (i.e. not all zeros)
    if(x!=0 && y!=0 && z!=0) {
        xVals.add(x);
        yVals.add(y);
        zVals.add(z);
        epochAvgVmVals.add(getVectorMagnitude(x,y,z));
    }
}
filter.filter(epochAvgVmVals); //filter epoch VM values
abs(epochAvgVmVals); //take abs(filtered VM - 1)
//calculate epoch summary values (after filtering)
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
writeLine(epochFileWriter, epochSummary);
```

<br>
<h5>Detect nonWear</h5>
To our knowledge only one wrist-worn non-wear time algorithm has been published, which identifies non-wear instances with a standard deviation of less than 13.0 mg (1 mg = 0.00981 m/s2) for at least two out of the three axes, or if the value range for at least two out of the three axes was less than 50 mg, with a minimum episode duration of 60 minutes [1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html), [4](http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0022922)

```python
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
<h5>Construct average day (diurnally adjusted)</h5>
We construct an average 1440 minute day from all available data recorded for each participant. Research has shown a similar approach to [be best capable of dealing with large periods of missing data as it takes into account the 24-hour cycle of human behaviour](http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0022922).

Other studies combine multiple days into an ‘average’ day [1](http://aje.oxfordjournals.org/content/early/2014/02/04/aje.kwt330.abstract.html), specifically averaging first/last days when more than 2 weekend days or more than five week days exist.

```python
#use python PANDAS framework to read in and store epochs
e = pd.read_csv(epochFile, index_col=dateColumn, parse_dates=True,
            header=headerSize)
#diurnal adjustment: construct average 1440 minute day
avgDay = e[['AvgVm']].groupby([e.index.hour, e.index.minute]).mean()
```

<br><br>
<h4> Summary Physical Activity Variable</h4>
We construct a physical activity outcome variable by taking the average sample value across the constructed average 1440 minute day.

```python
#return average minute score
return avgDay.mean()[0]
```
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
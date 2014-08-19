<h3>Methods Overview</h3>
Interpreted levels of physical activity can vary, as many approaches can be taken to extract summary physical activity information from raw accelerometer data. To minimise error and bias, it is therefore critical to make considered processing decisions based on peer-reviewed published evidence.

<h4>Data Preparation</h4>

<h5>Interpolate axes sampling to 100Hz</h5>

<h5>Highlight interrupts, and invalid values</h5>

<h5>Auto calibration</h5>


<h4>Vector Magnitude Processing</h4>

<h5>Convert x/y/z axes to vector magnitude</h5>

<h5>Filter signal</h5>


<h4>Physical Activity Analysis</h4>

<h5>Epoch generation</h5>

<h5>Detect nonWear</h5>

<h5>Construct average day (diurnally adjusted)</h5>


<h4> Summary Physical Activity Variable</h4>


Physical activity is a key health behaviour associated with a range of chronic diseases and premature mortality worldwide [1](http://www.sciencedirect.com/science/article/pii/S0140673612610319). One of the aims of UK Biobank is to provide new insights on population physical activity behaviour through collecting millions of raw accelerometer readings from each of its 100,000 participants. Accelerometers are free from bias associated with self-report such as social desirability, recall and comprehension difficulties [2](http://www.biomedcentral.com/content/pdf/1479-5868-8-44.pdf), [3](http://extranet.nuorisuomi.fi/download/attachments/3245041/The+Physical+Activity+Patterns+of+of+European+youth+with+reference+methods+of+assessment.pdf).

However, the accelerometer data in UK Biobank is currently not cleaned or prepared for health researchers. Therefore, an expert working group has been invited to help extract meaningful health information from this dataset.

Our software will allow non-specialists worldwide to benefit from the information currently locked within the accelerometer data of large health studies e.g. UK Biobank are asking 100,000 people to wear wrist-worn accelerometers for 1 week each, and will then monitor their health for the rest of their lives.
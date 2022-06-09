## Guide: How to create algorithms for finding network anomalies. 
In this guide, I will explain to you to code your own algorithms to find network anomalies. 
I will use the word 'detection method' from now on instead of algorithm, because it's more precise. 

Currently, we use the RIPE Atlas Streaming API in our project as base for our data. If you have never heard of it, 
you can check it out [here](https://beta-docs.atlas.ripe.net/apis/measurement-results/result-streaming.html).
 
Lets, start shall we?

## Installation:
If you have not already installed this project.
You can find 
[the installation guide here](https://github.com/Wolframfriele/ripe-alerts).    

## Quick Example:

Create a class, preferably inside the package 'anomaly_detection_reworked/detection_methods'.

in ``mycustomdetectionmethod.py``
```python
class MyCustomDetectionMethod(DetectionMethod):
    
    def on_result_response(self, data: dict):
        """ Method that will be called every time we receive a new result from the RIPE Streaming API.
            Data: dictionary """
        pass

    def on_startup_event(self):
        """ Method that will be called once the detection method has been loaded."""
        pass

    @property
    def get_measurement_type(self) -> MeasurementType:
        """ Property which will be used to select corresponding Measurement IDs. """
        return MeasurementType.TRACEROUTE
```

Don't forget to register the detection method. Open '/anomaly_detection_reworked/apps.py'

```python
from anomaly_detection_reworked.detection_methods.mycustomdetectionmethod import MyCustomDetectionMethod
anomaly_detection.add_detection_method(MyCustomDetectionMethod())
```

    

**Step 3:** Open 'backend/anomaly_detection_reworked/detection_methods'.

**Step 4:** Copy 'backend/anomaly_detection_reworked/detection_methods'.



## Guide: How to create algorithms for finding network anomalies. 
In this guide, I will explain to you to code your own algorithms to find network anomalies. 
I will use the word 'detection method' from now on instead of algorithm, because it's more precise. 

Currently, we use the RIPE Atlas Streaming API in our project as base for our data. If you have never heard of it, 
you can check it out [here](https://beta-docs.atlas.ripe.net/apis/measurement-results/result-streaming.html).
 
Lets, start shall we?

Installation:
**Step 1:** clone and install project. You can find 
[the installation guide here](https://github.com/Wolframfriele/ripe-alerts).    

**Step 2:** open your favorite code editor.

**Step 3:** Open 'backend/anomaly_detection_reworked/detection_methods'.

**Step 4:** Copy 'backend/anomaly_detection_reworked/detection_methods'.

## Quick Example:



`class EntryPointDelay(DetectionMethod):`
    `"""`
    `This Detection Method (algorithm) has not been finished. However, all methods work as supposed to.`
    `"""`

    `def on_result_response(self, data: dict):`
        `print(len(data.keys()))`
        `pass`

    `def on_startup_event(self):`
        `pass`

    `@property`
    `def get_measurement_type(self) -> MeasurementType:`
        `return MeasurementType.TRACEROUTE`


    
Don't forget to register the detection method. Open /anomaly_detection_reworked/apps.py

`from anomaly_detection_reworked.detection_methods.route_change import RouteChange

anomaly_detection = AnomalyDetection()
anomaly_detection.add_detection_method(EntryPointDelay())
`

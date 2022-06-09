## Guide: How to create algorithms for finding network anomalies. 
In this guide, I will explain to you to code your own algorithms to find network anomalies. 
I will use the word 'detection method' from now on instead of algorithm, because it's more precise. 

Currently, we use the RIPE Atlas Streaming API in our project as base for our data. 

If you have never heard of it, 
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
from anomaly_detection_reworked.detection_method import DetectionMethod
from anomaly_detection_reworked.measurement_type import MeasurementType

class MyCustomDetectionMethod(DetectionMethod):
    
    def on_result_response(self, data: dict):
        """ Method that will be called every time we receive a new result from the RIPE Streaming API.
            Data: dictionary """
        pass

    def on_startup_event(self):
        """ Method that will be called once the detection method has been loaded."""
        print("Hello world!")

    @property
    def get_measurement_type(self) -> MeasurementType:
        """ Enum Property which will be used to select corresponding Measurement IDs. """
        return MeasurementType.TRACEROUTE
```

Don't forget to register the detection method! 

Open ```/anomaly_detection_reworked/apps.py``` and add the following code.

```python
from anomaly_detection_reworked.detection_methods.mycustomdetectionmethod import MyCustomDetectionMethod
anomaly_detection.add_detection_method(MyCustomDetectionMethod())
```

Now, run it as usual:
```bash
docker-compose up
```

You will the Terminal output:
```bash
Started Anomaly Detection!
Hello World
Successfully connected to the RIPE Atlas Streaming API.
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
June 09, 2022 - 07:55:26
Django version 3.2.9, using settings 'backend.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CONTROL-C.
```

## Troubleshooting:
If for some reason, the Terminal output prints: 
``Start-up canceled. At least one measurement ID is required to start up the Streaming API.
``

Make sure to select an Autonomous System Number! 

Open your browser at [http://localhost:8080/.](http://localhost:8080/.)
Select Settings -> enter an ASN.

Restart the Docker Container!
In order to exchange data between the twe seperate threads, the system uses the data_manager and queue_manager interfaces.
These are described in more detail here

# Data Manager
The data manager provides the last recorded values from the gathering backend.
If in the current runtime no gathering of the requested resource has been done, the data_manager will return None.

### Get the last saved measurement

    def getMeasurement(component, metric, args=None):

Example:
```
import data_manager
lastData = data_manager.getMeasurement("cpu","usage")
print(lastData) # Will print the latest CPU Usage if it was already recorded
```

### Set a new measurement

    def setMeasurement(component, metric, value, args=None):

Example:
```
impor data_manager
data_manager.setMeasurement("cpu","usage",10)
```

# Queue Manager
The Queue Manager is also a way to get measurement values however it also provides methods to send data requests to the gathering side and the implementation is quite different.
The system relies on Python's queue module which is quite useful if real-time data is being sent to the client via Websockets or something similar.
It is not advised to directly access the queues. Rather the following methods should be used.


### Read a measurement from the queue

### Put a measurement into the queue

### Set the gathering rate of the specified component/metric

### Send a single new data request


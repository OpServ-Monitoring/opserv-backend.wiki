To communicate between the gathering- and main-thread Python Queues are used.
See: https://docs.python.org/3/library/asyncio-queue.html

In this document the data structures sent in each queue are described.

### Real-Time Data Queue DEPRECATED

    queueManager.realTimeDataQueue
This queue sends the measured data to the REST-API to be used for real-time data sending. The main reason for this is to avoid unneccesary frequent database access.

Right now this specification categorizes every data gathered by the backend as measurement. So even CPU-Names or the number of cores are contained in this category.

The structure is (dictionary):

    {"hardware": STRING, "measureType": STRING, value: STRING/FLOAT}

* hardware: This specifies the hardware from where the measurement was taken (e.g. cpu, gpu, ram)
* measureType: This specifies the kind of measurement (temperature, usage, name)
* value: The value can be either a float containing somekind of number for usage for example or could be a string for other kind of measurements

### Request Immediate Data Queue

This queue is used to request immediate new data from the backend. Think of it like a refresh button the user clicked.

    queueManager.requestDataQueue

The structure is (dictionary):

    {"hardware": STRING, "measureType": STRING}

* hardware: See above for definition
* measureType: See above for definition

### Set Data Gathering Rate

The data in this queue specifies the rate at which measurements for specific hardware are taken.

    queuemanager.setGatheringRateQueue

The structure is (dictionary):

    {"hardware": STRING, "measureType": STRING, delayms: INTEGER}

* hardware: See above for definition
* measureType: See above for definition
* delayms: This specifies the time in milliseconds between measurements. E.g. a value of 1000 will take a measurement every second. Also note that a zero will disable the rate gathering.
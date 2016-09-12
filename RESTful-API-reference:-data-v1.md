
    Please note: This page needs further improvment and is subject of change

# Introduction

## General response structure

## General API structure

# API reference

[/](#)  
[/components](#components)  
[/components/cpus](#componentscpus)  
[/components/cpus/{ID}](#componentscpusid)  
[/components/cpus/{ID}/usage](#componentscpusidusage)  
[/components/cpus/{ID}/temperature](#componentscpusidtemperature)  
[/components/cpus/{ID}/info](#componentscpusidinfo)  
[/components/cpus/{ID}/frequency](#componentscpusidfrequency)  


### /

### /components

### /components/cpus
Represents a collection of all cpus connected to the system at the moment.

### /components/cpus/{ID}
Represents a cpu having the specified ID.

### /components/cpus/{ID}/usage
Represents the usage in percent of a cpu having the specified ID.

The dataset can either depending on the submitted request headers include the newest data or a number of datapoints in a given timespan.

### /components/cpus/{ID}/temperature
Represents the temperature of a cpu having the specified ID.

The dataset can either depending on the submitted request headers include the newest data or a number of datapoints in a given timespan. 

Request-Headers:
realtime: false/0 OR true/1, default 0, if set true start and end are ignored

start: millis, default 0
end: millis, default current millis
limit: int, default 20
unit: c(elsius) OR f(ahrenheit), default celsius

|key|description|possible values|mandatory|default value|
|:---:|:-----:|---|---|---|
|realtime|boolean indicating realtime or not|false, 0  true, 1|no|0 [false]|
|start|millis epoch time...|any positive integer|no|0|
|end|millis epoch time...|any positive integer|no|0|
|limit|millis epoch time...|any positive integer greater 0, max out at?|no|50|
|unit|string indicating c or f|one of the strings c, celsius, f, fahrenheit|no|c|


example: GET /components/cpus/{ID}/temperature?realtime=0&start=

### /components/cpus/{ID}/info

### /components/cpus/{ID}/frequency
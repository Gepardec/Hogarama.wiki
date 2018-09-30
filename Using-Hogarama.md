This page describes how to use Hogarama to care for your plants.

## Configure the watering strategy

Watering the plans uses the following algorithm:
1. Compute the average sensor value for a sensor with name `sensorName` during the last `measureInterval` minutes
1. If the result is lower than `lowWater`, activate the actor (pump) with name `actorName` for `waterDuration` seconds.

The default for these values (for the sensor with name `GruenerGepard`) is:
```
"sensorName" : "GruenerGepard",                                                                                                                                                                  
"actorName" : "GruenerGepard",                                                                                                                                                            
"measureInterval" : 1,                                                                                                                                                                    
"lowWater" : 0.2,                                                                                                                                                                         
"waterDuration" : 5                                                                                                                                                                       
```

As for now there is no GUI tho change these values. If you want to change the values, do the following:

[Login-to-mongodb](Login-to-mongodb)



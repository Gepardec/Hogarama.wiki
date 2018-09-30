This page gives some hints how you can troubleshoot various problems with Hogarama

## Website shows "Could not load data. Please try again later."

The error says that JBoss didn't find any data in the Mongodb. There can be several reasons for this.
* The Client didn't send data
* Fluentd didn't forward the data
* The connection from Hogajama (JBoss) to MongoDB is lost
* MongoDB is down

### Test with Mock GUI
The easiest way to check whether the server part is functional is to use the [Raspberry-PI-Mocks-GUI](Raspberry-PI-Mocks-GUI). Just open the Url and run a few values. It sends data to AMQ. If it works the OpenShift part works correctly and its probably a client issue.

### Check Logs
First thing is to check the Logs of the pods from the Fluentd, Hogajama and Mongodb. In Fluentd you should see something like this:
```
2018-09-30 21:38:32.334158357 +0200 habarama: {"sensorName":"GruenerGepard","type":"sparkfun","value":73,"location":"Wien","version":1,"time":"2018-09-30T21:38:32+02:00"}
2018-09-30 21:38:49.339616481 +0200 habarama: {"sensorName":"GruenerGepard","type":"sparkfun","value":75,"location":"Wien","version":1,"time":"2018-09-30T21:38:49+02:00"}
2018-09-30 21:39:06.346601746 +0200 habarama: {"sensorName":"GruenerGepard","type":"sparkfun","value":72,"location":"Wien","version":1,"time":"2018-09-30T21:39:06+02:00"}
2018-09-30 21:39:23.357627899 +0200 habarama: {"sensorName":"GruenerGepard","type":"sparkfun","value":73,"location":"Wien","version":1,"time":"2018-09-30T21:39:23+02:00"}
2018-09-30 21:39:40.369556706 +0200 habarama: {"sensorName":"GruenerGepard","type":"sparkfun","value":72,"location":"Wien","version":1,"time":"2018-09-30T21:39:40+02:00"}
```
If something is wrong, you most likely see some Error messages in the logs

### Check for data in MongoDB

[Login-to-mongodb](Login-to-mongodb)
Then read the data:
```
> show collections                                                                                                                                                                                
habarama                                                                                                                                                                                          
watering                                                                                                                                                                                          
wateringConfig                                                                                                                                                                                    
> db.habarama.find()                                                                                                                                                                              
{ "_id" : ObjectId("5bafc64371a07b000b392391"), "sensorName" : "Mock Sensor", "type" : "wasser", "value" : 50, "location" : "Wien", "version" : 0, "time" : ISODate("2018-09-29T18:36:48.840Z") } 
{ "_id" : ObjectId("5bafc64671a07b000b392392"), "sensorName" : "Mock Sensor", "type" : "wasser", "value" : 50, "location" : "Wien", "version" : 0, "time" : ISODate("2018-09-29T18:36:51.833Z") } 
{ "_id" : ObjectId("5bafc64971a07b000b392393"), "sensorName" : "Mock Sensor", "type" : "wasser", "value" : 70, "location" : "Wien", "version" : 0, "time" : ISODate("2018-09-29T18:36:54.830Z") } 
{ "_id" : ObjectId("5bb0743171a07b000b392394"), "sensorName" : "GruenerGepard", "type" : "sparkfun", "value" : 33, "location" : "Wien", "version" : 1, "time" : ISODate("2018-09-30T06:58:54.807Z"
) }                                                                                                                                                                                               
{ "_id" : ObjectId("5bb0744271a07b000b392395"), "sensorName" : "GruenerGepard", "type" : "sparkfun", "value" : 26, "location" : "Wien", "version" : 1, "time" : ISODate("2018-09-30T06:59:11.826Z"
) }                                                                                                                                                                                               
{ "_id" : ObjectId("5bb0745371a07b000b392396"), "sensorName" : "GruenerGepard", "type" : "sparkfun", "value" : 29, "location" : "Wien", "version" : 1, "time" : ISODate("2018-09-30T06:59:28.846Z"
```

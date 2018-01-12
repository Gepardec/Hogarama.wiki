Raspberry take care of sending data to the Cloud. The connection has following parts:
* RaspberryPi with sensor: Reads data from the real world.
* Client: Transforms input from Raspberry pins to Hogajama accepted format.  
* MQTT Broker: MQTT is used as a transport protocol between the Client and Hogajama. 
* Hogajama: Stores data und displays it to the users.

# Hogajama message format:
```
{
  "sensorName": <sensorName>,
  "type": <sensorType>,
  "value": <value>,
  "location": <location>,
  "version": <version>
}
```

# Client

# MQTT Broker connection

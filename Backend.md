# REST-Service
Data can be retrieved via REST Service:
### Sensor names:
https://hogajama-57-hogarama.cloud.itandtel.at/hogajama-rs/rest/sensor/
### Sensor data:
https://hogajama-57-hogarama.cloud.itandtel.at/hogajama-rs/rest/sensor/allData

Resultset can be limited by 
* maximum number of data points: add ?maxNumber=yourNumber
* sensor name: add ?sensor=yourSensorName
* both: add ?maxNumber=yourNumber&&sensor=yourSensorName

For example: https://hogajama-57-hogarama.cloud.itandtel.at/hogajama-rs/rest/sensor/allData?maxNumber=10&&sensor=Pflanze
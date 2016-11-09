Habarama is a part of the Hogarama Project responsible for collecting data and controlling gadgets. It uses [MQTT](http://mqtt.org) to interconnect the [Raspberries](https://www.raspberrypi.org) and [OpenHab](http://www.openhab.org) to collect data from sensors. 

## Architecture

## Build
```
docker build -t habarama Habarama/docker
``` 

## Usage
The following command will run Habarama with default configuration on the host machine:
```
docker run -p 8080:8080 habarama
```
Visit [localhost:8080](http://localhost:8080) to see the result.

**NOTE:** This is not the preferred method to get Habarama up and running. To properly run the container, please specify the configuration.

```
docker run \
       -p 8080:8080 \
       -v configuration-dir:/OpenHab/configurations \
       -d \
       habarama
```
   

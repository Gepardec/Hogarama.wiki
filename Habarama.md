Habarama is a part of the Hogarama Project responsible for collecting data and controlling gadgets. It uses [MQTT](http://mqtt.org) to interconnect the [Raspberries](https://www.raspberrypi.org) and [OpenHab](http://www.openhab.org) to collect data from sensors. 

## Architecture

## Build
```
docker build -t habarama Habarama/docker .
``` 

**NOTE:** For Raspberry build please first modify Dockerfile.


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

## Example configuration
The project repository contains a directory named with example configurations. This directory can be found under `Hogarama/Habarama/docker/example` and contains following configuration.

### System info configuration
This configuration set up single OpenHab instant. The system-info-binding is used to displays informations about running system. The configuration can be found in `configurations` directory. To use this configuration simply mount this directory in container under `/OpenHab/configurations`.

### MQTT configuration
Coming soon.

## Raspberry Manual Installation

Raspberry Installation (Step by Step):

* https://www.raspberrypi.org/learning/noobs-install/

* Update and Upgrade
      * apt-get update
      * apt-get upgrade

* WIFI configuration:
      * change the content of /etc/wpa_supplicant/wpa_supplicant.conf
```
country=GB
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
        ssid="{SSID}"
        scan_ssid=1
        psk="{PASSWORD}"
        mode=0
        proto=WPA2
        key_mgmt=WPA-PSK
        pairwise=CCMP
        group=CCMP
        auth_alg=OPEN
        id_str="raspi"
        priority=1
}
```

* -Docker installation:
    * curl -sSL https://get.docker.com | sh
    * sudo usermod -aG docker pi

* -Project installation:
    * git clone https://github.com/Gepardec/Hogarama.git
    * docker build Dockerfile

## Troubleshooting

### libsigar-arm-linux.so for raspberry
```
wget http://sourceforge.net/projects/sigar/files/sigar/1.6/hyperic-sigar-1.6.4-src.tar.gz
tar -zxf hyperic-sigar-1.6.4-src.tar.gz
cd hyperic-sigar-1.6.4-src/bindings/java
ant
```
Path to libsigar-arm-linux.so file: `sigar-bin/lib/libsigar-arm-linux.so`. To test run: `java -jar sigar-bin/lib/sigar.jar`.


   
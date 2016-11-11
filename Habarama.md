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

#Manual Installation

Raspberry Installation (Step by Step):

* https://www.raspberrypi.org/learning/noobs-install/

* Update and Upgrade
      * apt-get update
      * apt-get upgrade

* WIFI configuration:
      * change content of /etc/wpa_supplicant/wpa_supplicant.conf
    
c`ountry=GB`
`ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev`
`update_config=1 `

`network={`
        `ssid="Gepardec"`
        `scan_ssid=1`
        `psk="ansoMenOrkSmulUE"`
        `mode=0`
        `proto=WPA2`
        `key_mgmt=WPA-PSK`
        `pairwise=CCMP`
        `group=CCMP`
        `auth_alg=OPEN`
        `id_str="raspi"`
        `priority=1`
`}`

Change ssid and psk!

* -Docker installation:
    * curl -sSL https://get.docker.com | sh
    * sudo usermod -aG docker pi

* -Project installation:
    * git clone https://github.com/Gepardec/Hogarama.git
    * docker build Dockerfile


   

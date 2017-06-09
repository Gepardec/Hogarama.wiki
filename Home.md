Welcome to the Hogarama wiki!

Hogarama is a internal project from [Gepardec](http://www.gepardec.com) to experiment with some technologies.

One part runs in the [Cloud](/Gepardec/Hogarama/wiki/Cloud), the other is installed on [Raspberry Pi](/Gepardec/Hogarama/wiki/Habarama).

For futher information about the frontend and backend take a look at [Hogajama](/Gepardec/Hogarama/wiki/Hogajama).

## Architecture
![Architecture Sketch](https://cloud.githubusercontent.com/assets/1012746/18584233/af9a7d6a-7c0f-11e6-8bb2-07e6efde5209.jpg)

Various sensors or actors can be connected to a Raspberry Pi Cluster. The Raspberry Pis (we sometimes call it R3.14, not to be confused with R2D2 ;-) are connected with the cloud. The cloud application runs on OpenShift. Users connect via Browser or Mobile App to the cloud application.

The project consists of three main parts:
* Sensor network
* Cloud control server
* Client application

### Requirements

1. The cloud app provides services for multiple tenants
1. The application is meant to be scalable. There should be no practical limit in the number of sensors or tenants
1. The data from the tenants should be separated or analysed together depending on privacy requirements.

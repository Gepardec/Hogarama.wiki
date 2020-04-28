If you want to develop Hogajama locally, you can start a local WildFly/JBoss and connect to PostgreDB, MongoDB and AMQ that is running local on Openshift in Docker. For this the PostgreDB, MongoDB and AMQ port on OpenShift will be forwarded to localhost. In the following we describe this in detail.

## Prerequisites
* JBoss (tested with Wildfly 11, EAP 7.0.0)
* Docker (tested with Version 2.1.0.5)
* oc commandline-tool (connect to your project on openshift)
* helm (package-manager for kubernetes)
* chocolatey (windows only)
* git-bash (windows only)

Deployments
* hogajama-rs
* hogajama-frontend
* Hogajama-angular-frontend

## Setup Prerequisites






------------------------------------------------
Bash:
```
MONGODB=$(oc get pods -o=custom-columns=NAME:.metadata.name -l name=mongodb --no-headers=true)
oc port-forward $MONGODB 27017
```
PowerShell:
```
$MONGODB = oc get pods -o=custom-columns=NAME:.metadata.name -l name=mongodb --no-headers=true
oc port-forward $MONGODB 27017
```
## Connect to JBoss
Start JBoss (standalone.sh) an connect to http://localhost:8080

## Setup with JBoss Setup Scripts
If you you use [JBSS](https://github.com/Gepardec/JBSS), you can install JBoss with help of `Hogajama/configuration/local_configuration`

`myjboss configure Hogajama/configuration/local_configuration`


## Troubleshooting
Website shows "Could not load data. Please try again later."
* You didn't send data. You can send data with [Raspberry-PI-Mocks-GUI](Raspberry-PI-Mocks-GUI)
* Check if you are still connected to MongoDB. Sometimes connection is lost.
* If you just added the environment variables, restart your JBoss, IDE
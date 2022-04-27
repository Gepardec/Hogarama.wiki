OUTDATED - Only parts of this are up-to-date

If you want to develop Hogajama locally, you can start a local WildFly/JBoss and connect to PostgreDB, MongoDB and AMQ that is running local on Openshift in Docker. For this the PostgreDB, MongoDB and AMQ port on OpenShift will be forwarded to localhost. In the following we describe this in detail.

## Prerequisites
* JBoss (tested with Wildfly 23.0.1.Final)
* Docker (tested with Version 2.1.0.5)
* oc commandline-tool (connect to your project on openshift)
* helm (package-manager for kubernetes)
* chocolatey (windows only)
* git-bash (windows only)

Deployments
* hogajama-rs
* hogajama-frontend
* hogajama-angular-frontend

## Create JBossEAP Server
* to create a JBossEAP Server with Hogarama specific Settings run the following shell/batch File:
  * Linux: _Hogajama/configuration/configure_local_jboss.sh_ (You should be in the Folder where the shell File is located; maybe run with sudo, but consider JBOSS_RELASE path)
  * Windows: _Hogajama/configuration/configure_local_jboss.cmd_

  **Attention: Before you run the .sh/.cmd File, please reade the next Section "Setup JBossEAP Server Prerequisites"**

## Setup JBossEAP Server Prerequisites
* place the needed/preferred eap server as a .zip File in your Downloads Folder from your User (z.B.: standard: "jboss-eap-7.0.0.zip")
  * (when you want another JBoss version, then you have to edit the .sh/.cmd file)
* add insecure-registries to Docker
  * MacOS:
    * Navigate in the Docker Desktop Application to Preferences/Docker Engine
    * add `"insecure-registries":["172.30.0.0/16"]` to the daemon settings
    * Apply changes & restart
  * Linux:
    * create daemon.json File in _etc/docker_
    * add {"insecure-registries":["172.30.0.0/16"]}
    * Terminal:
      ```
      systemctl daemon-reload
      systemctl restart docker.service
      ```
  * Windows:
    * Navigate in the Docker Desktop Application to Settings/Daemon
    * Insecure registries: Add 172.30.0.0/16
* dos2unix shell scripts (windows only)
  * open the git bash in _Hogajama/configuration/local_configuration_
  * type: `dos2unix *.sh`
* following ports are used during the installation: 5432, 27017, 61616
  * make sure none of them is in use
* No local Database (mongo, postgre) should be running
* helm (if not already installed)
  * MacOS:
    * `brew install helm`
  * Linux:
    * `sudo snap install helm --classic`
  * Windows: 
    * helm can be installed through chocolatey: https://chocolatey.org/install
    * after the installation of chocolatey, run following command in the console: `choco install kubernetes-helm`
* When you are finished with all those Steps, you are know able to run the shell/batch File. A new Folder in the same Directory called _jboss_ should be created.

## After successful Creation of the JBossEAP Server
* change owner of the jboss Folder and all Files, Folders in it (Linux only):
  * `sudo chown -R $(whoami)`
* Check whether the _standalone.xml_ contains the hogajama Datasource. If not something went wrong during the creation.
* If everything looks good, you can add this new JBossEAP Server to your preferred IDE.

## Start all required Services for the local Development:
* navigate to _Templates/local_openshift_
  * run `startAll.sh -h`
    * Linux: run in Terminal
    * Windows: run in git bash
* Now you see a few options to start certain Services. The minimum to run Hogarama is -cap.
* Your local openshift cluster with amq and postgre should be running now.

## Portforward
* Portforward postgre: `oc port-forward postgresql-postgresql-0 5432`
* Portforward AMQ: `oc port-forward $AMQ-POD-NAME 61616 `
* Portforward MongoDB: `oc port-forward  $MONGODB-POD-NAME 27017 `

## Environment Variables (Eclipse only, because Eclipse doesn´t use the own created standalone.bat for the jboss start)
* Jboss - Admin Console (Enter) - Open Launch Configuration - Environment - Add...
* On the End of the standalone.conf.bat File in your jboss installation folder, you will find all environment variables. Add them all to the jboss Launch Configuration.

## Deployment
* After you started all necessary Services and all portforwards were successful, you can now deploy the Projects to your generated JBossEAP Server.

## Troubleshooting
Website shows "Could not load data. Please try again later."
* You didn't send data. You can send data with [Raspberry-PI-Mocks-GUI](Raspberry-PI-Mocks-GUI)
* Check if you are still connected to MongoDB. Sometimes connection is lost.
* If you just added the environment variables, restart your JBoss, IDE

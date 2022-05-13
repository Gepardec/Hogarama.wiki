**NEED TO BE TESTED ON WINDOWS WITH ADAPTION OF THIS PAGE (IF NEEDED)! **

If you want to develop Hogajama locally, you can start a local JBoss and connect to PostgreSQL, that is running in OpenShift 4.

In the following we describe this in detail.

Following deployments are on the JBoss:
* hogajama-rs
* hogajama-frontend
* hogajama-angular-frontend

## Prerequisites

* JBoss (tested with Wildfly 23.0.1.Final)
* oc commandline-tool (v4.2.0)
* helm (package-manager for kubernetes)
* chocolatey (windows only)
* git-bash (windows only)

## Setup JBoss Server Prerequisites

* following ports are used during the installation: 5432
  * make sure none of them is in use
* helm
  * MacOS: `brew install helm`
  * Linux: `sudo snap install helm --classic`
  * Windows:
    * helm can be installed through chocolatey: https://chocolatey.org/install
    * after the installation of chocolatey, run following command in the console: `choco install kubernetes-helm`
* Make sure the current OpenShift project is your own by running `oc project`
  * You can switch to your project with `oc project my-hogarama-playground`

## Start all required services for the local development

### Postgres

In our case postgres is running in OpenShift and we use port-forwarding to create a connection to it.
Feel free to use other setups of postgres using e.g. Docker!

1. [Postgres on OpenShift via HelmChart](../blob/master/OpenShift3/Templates/postgres/README.md)
2. Portforward: `oc port-forward service/postgresql 5432:5432`

## Create JBoss Server

Place the server source folder as a .zip file in your `Downloads` folder from your user. In this case there is a `wildfly-23.0.1.Final.zip` in the Downloads folder.

Clone JBoss Setup Scripts and setup JBSS environment:

```
git clone git@github.com:Gepardec/JBSS.git
./JBSS/bin/setup.sh -i hogajama -r wildfly-23.0.1.Final
echo export ENV_FILE=`pwd`/Hogarama/codereadyworkspace/hogarama_local.env >> ~/.hogajamarc
```

Have a look to the `hogarama_local.env` file, this is the configuration of your local hogajama

Configure your local JBoss:

```
cd  Hogarama/Hogajama/configuration/local_configuration/
hogajama configure .
```

Use `hogajama help` to find out more.

You may stop the unused MDB to prevent warnings in jboss-cli: `/deployment=hogajama-rs-0.0.1-SNAPSHOT.war/subsystem=ejb3/message-driven-bean=WateringMDB:stop-delivery`

## Deployment

* After you started all necessary Services and all portforwards were successful, you can now deploy the Projects to your generated JBossEAP Server.

## Troubleshooting

Website shows "Could not load data. Please try again later."
* You didn't send data. You can send data with [Raspberry-PI-Mocks-GUI](Raspberry-PI-Mocks-GUI)
* Check if you are still connected to MongoDB. Sometimes connection is lost.
* If you just added the environment variables, restart your JBoss, IDE

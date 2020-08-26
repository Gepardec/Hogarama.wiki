This page and its subpages explain how to setup, deploy and use the hogarama project.

We often provide scripts for automated installing, but if that doesn't work for some reason we also provide a manual installation instruction.

There are more than one ways to setup a local (development-)environment for Hogarama and some developer prefer one and others another. So you might find more than one description to accomplish the same.

## CodeReady Workspaces
First you need access to our [Openshift4 Cluster](https://console-openshift-console.apps.p.aws.ocp.gepardec.com/).  
All you need for this setup is a browser to develop Hogarama.  
Follow the instructions in [CodeReady Workspaces](CodeReady-Workspaces).

## OpenShift

To work with the server part of the project, you need OpenShift. To configure it locally, you have the following options:
* Using [Minishift](https://docs.okd.io/latest/minishift/): See [Setup-Minishift-Development-Environment](Setup-Minishift-Development-Environment)
* Using [oc cluster up](https://github.com/openshift/origin/blob/master/docs/cluster_up_down.md): See [Local-OpenShift-with-oc-cluster-up](Local-OpenShift-with-oc-cluster-up)

## JBoss Server

To develop for the JBoss (WildFly) part Hogarama, you have the following Options:
* Do **everything on OpenShift** including the IDE. This is described in [Setup-Minishift-Development-Environment](Setup-Minishift-Development-Environment).
* Develop with a **local IDE** but deploy the container in OpenShift. This is described at the end of [Local-OpenShift-with-oc-cluster-up](Local-OpenShift-with-oc-cluster-up).
* Develop and run **JBoss locally** and use port-forwarding to connect to the Mongo-DB in OpenShift. This is decribed in [Local-JBoss-Development](Local-JBoss-Development).

## Raspberry Pi

See [Habarama-Setup-Guide](Habarama-Setup-Guide)

# Overview
This section describes how a local OpenShift instance can be started, followed by creating a new project from a Hogarama-template. The goal is to have a running OpenShift instance with a complete Hogarama-project.

# Using the OpenShift Client

## Prerequisites
* [Docker with IPv6](https://docs.docker.com/engine/userguide/networking/default_network/ipv6/)
 > Start docker daemon with `--ipv6` flag.
* OpenShift Client needs to be installed and [configured](https://github.com/openshift/origin/blob/master/docs/cluster_up_down.md#getting-started).

## Hogarama from template
### Linux
`${HOGARAMA_HOME_DIR}/Templates/local_openshift/startAll.sh` can be used to start a local OpenShift instance, and create a project "hogarama".

### Windows
`${HOGARAMA_HOME_DIR}/Templates/local_openshift/startAll.cmd` can be used to start a local OpenShift instance, and create a project "hogarama".

### Insert test-data
Sensor data can be inserted into the MongoDB via the script `${HOGARAMA_HOME_DIR}/Templates/testdata/remote-insert-data.sh`

### Build from local source
If you want to build hogajama from your local source instead of the GitHub-repository, use `${HOGARAMA_HOME_DIR}/Templates/local_openshift/s2i_hogajama.sh`



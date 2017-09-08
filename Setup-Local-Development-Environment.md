# Install the CDK (Linux - automatic)

1. Download the InstallFiles Folder
1. Move Folder to desired installation directory
1. Run init.sh
1. If this doesn't work install the CDK manually

### Install the CDK (Linux - manually)
Download CDK:
* https://developers.redhat.com/products/cdk/download/
* https://access.redhat.com/documentation/en-us/red_hat_container_development_kit/3.0/html/installation_guide/installation-overview

First check if the BIOS supports hardware virtualization by entering the following command in a terminal window:

```
lsmod | grep kvm
```

Depending on your processor the output should be one of the following:

**Intel**
```
kvm
kvm_intel
```

**AMD**
```
kvm
Kvm_amd
```

If the output doesn't look like this for you, you need to inform yourself how to turn on hardware virtualization in your BIOS.

## Installing KVM Driver (https://fedoraproject.org/wiki/Getting_started_with_virtualization)

```
sudo yum install virt-manager libvirt libvirt-python python-virtinst

sudo curl -L https://github.com/dhiltgen/docker-machine-kvm/releases/download/v0.7.0/docker-machine-driver-kvm -o /usr/local/bin/docker-machine-driver-kvm

sudo chmod +x /usr/local/bin/docker-machine-driver-kvm

sudo dnf install libvirt qemu-kvm

sudo usermod -a -G libvirt <username>

newgrp libvirt

dnf install @virtualization

systemctl enable libvirtd

systemctl start libvirtd
```

Check if the KVM driver is running:
```
systemctl status libvirtd
```

```
usermod -a -G libvirt $USER
```

## Installing Xhyve Driver:

```
sudo curl -L https://github.com/zchee/docker-machine-driver-xhyve/releases/download/v0.3.1/docker-machine-driver-xhyve -o /usr/local/bin/docker-machine-driver-xhyve

sudo chown root:wheel /usr/local/bin/docker-machine-driver-xhyve

sudo chmod u+s /usr/local/bin/docker-machine-driver-xhyve
```

## Installing CDK:

Create File /etc/yum/repos.d/rh-devsuite.repo

```
sudo touch /etc/yum/repos.d/rh-devsuite.repo
sudo chmod ug+rw /etc/yum/repos.d/rh-devsuite.repo
gedit ug+rw /etc/yum/repos.d/rh-devsuite.repo
```

Now copy the following in the file
```
[rh-devsuite]
name=Red Hat Developemnt Suite RPMs
baseurl=file://opt/rh-devsuite-repo/
gpgkey=https://www.redhat.com/security/data/a5787476.txt
enabled=1
gpgcheck=1
```

Create link to the minishift file in a directory which is in $PATH
```
sudo ln -s /var/lib/cdk-minishift-3.0.0/minishift /usr/bin/minishift
```

Setup minishift
```
minishift setup-cdk --force --default-vm-driver="kvm"
```

Create link to the oc file in a directory which is in $PATH
```
sudo ln -s /home/$(whoami)/.minishift/cache/oc/v3.5.5.8/oc /usr/bin/oc
```

**If you are on RHEL** enter the following command in a terminal window
```
minishift oc-env
```

### Register VM:

There are two options to start the CDK:
The first is by storing the login username and password in global variables

```
export MINISHIFT_USERNAME=<Red_Hat_username>
export MINISHIFT_PASSWORD=<Red_Hat_password>
minishift start
```

**OR**

The second way is by giving the username and password as parameters to the minishift start command
```
minishift --username=<Red Hat username> --password=<Red Hat password> start
```

**Logout offline:**
```
minishift stop --skip-unregistration
```

**Login offline:**
```
minishift start --skip-registration
```

## Installing Docker:

```
sudo dnf install docker-engine
```

```
sudo systemctl start docker.service
```
**OR**
```
sudo dockerd
```
Docker needs to be running in the background.

# Install the CDK (MAC - manually)
_Note that you need to have the root user enabled_ 

_Based on https://access.redhat.com/documentation/en-us/red_hat_container_development_kit/3.0/html/installation_guide/ _

Login as admin in a terminal window (In admin mode)
```
su <admin-user>
```

Update homebrew (In admin mode)
```
brew-update
```

Install xhyve drivers (In admin mode)
```
brew install --HEAD xhyve
```

Install the latest xhyve docker machine driver (In admin mode)
```
brew install docker-machine-driver-xhyve
```

This driver requires superuser privileges to access the hypervisor. To enable, execute (In admin mode)
```
sudo chown root:wheel $(brew --prefix)/opt/docker-machine-driver-xhyve/bin/docker-machine-driver-xhyve
sudo chmod u+s $(brew --prefix)/opt/docker-machine-driver-xhyve/bin/docker-machine-driver-xhyve
```

Download CDK from https://access.redhat.com/downloads/content/293 

Make downloaded file executable (In admin mode)
```
chmod +x cdk-3.0-2-minishift-darwin-amd64 
```

Move the file to the /users/Shared/ directory (In admin mode)

Create a symbolic link to the CDK named “minishift” (In admin mode)
```
sudo mkdir -p /usr/local/bin
Sudo ln -s /users/Shared/cdk-3.0-2-minishift-darwin-amd64 ./usr/local/bin/minishift
```

Setup Minishift 
```
minishift setup-cdk
```

Create symbolic link to the “oc” command (In admin mode)
```
sudo ln -s  /Users/ckofler/.minishift/cache/oc/v3.5.5.8/oc /usr/local/bin/oc
```

Enter you redhat subscription credentials (redhat developer account) 
```
export MINISHIFT_USERNAME=<Red_Hat_username>
export MINISHIFT_PASSWORD=<Red_Hat_password>
```

Start the whole thing (online) 
```
minishift start --alsologtostderr --vm-driver=xhyve
```

Start (offline)
```
minishift start --alsologtostderr --vm-driver=xhyve --skip-registry-check
```

Troubleshooting Mac

The route to the docker-registry contains an invalid hostname and thus TLS authentication does not work. Workaround (in progress):
```
Oc route delete docker-registry
oc login -u system:admin
oc expose service docker-registry --hostname=docker-registry-default.192.168.64.2.nip.io -n default
```

## Testing if the CDK works (with sample from the internet)

Create a Node.js example app.
```
oc new-app https://github.com/openshift/nodejs-ex -l name=myapp
```

Track the build log until the app is built and deployed.
```
oc logs -f bc/nodejs-ex
```

Expose a route to the service.
```
oc expose svc/nodejs-ex
```

Check the status
```
oc status
```

The output will show you the URL where the service is running (e.g. http://nodejs-ex-myproject.192.168.64.2.nip.io)


# Building Hogarama locally (automatic)

1. Download the GitHub Project as zip
1. Unzip it on your machine in a desired directory
1. Navigate in the template folder
1. Navigate to local_openshift
1. run startAll.sh

# Building Hogarama locally

1. Download the GitHub Project as zip
1. Unzip it on your machine in a desired directory
1. Navigate in the template folder

```
oc login -u system:admin
oc policy add-role-to-user system:image-pusher developer
cd <Hogarama_Home>/Hogarama/template/local_openshift
oc create -f alltemplates.yaml -n openshift
oc create -f hogaramaimagestreams.yaml -n openshift
oc login -u developer
oc new-project hogarama
oc create is hogajama
oc create is fluentd
oc create is debian
oc process -f hogaramaOhneHost.yaml | oc create -f -
oc login -u developer -p developer
OPENSHIFT_TOKEN=$(oc whoami -t)
OPENSHIFT_TOKEN=$(oc whoami -t)
docker login -u developer -p ${OPENSHIFT_TOKEN} 172.30.1.1:5000
docker pull debian:stretch-slim
docker tag debian:stretch-slim 172.30.1.1:5000/hogarama/debian:stretch-slim
docker push 172.30.1.1:5000/hogarama/debian:stretch-slim
```

# Putting in Test Data

```
Hogarama-master/template$ ./insert-data.sh
```
OR 

```
Hogarama-master/template$ ./remote-insert-data.sh
```

# Useful commands

**Open the openshift web console**

```
minishift console
```

**View minishift logs**

```
minishift logs
```

**Find out the IPs uses by the Openshift cluster**

```
oc get svc -n default
```

# Installing JBoss Development Studio in OpenShift Pod (Linux - automatic)

* Download the InstallFiles Folder
* Move Folder to desired installation directory
* Run initGuacaWithYaml.sh
* If this doesn't work install it manually

# Installing JBoss Development Studio in OpenShift Pod (Linux - automatic Ver 2)

* Download the InstallFiles Folder
* Move Folder to desired installation directory
* Run initGuaca.sh
* If this doesn't work install it manually

# Installing JBoss Development Studio in OpenShift Pod (Linux - manually)

Original tutorial: https://github.com/rlucente-se-jboss/jbds-via-html5

First, create a project for guacamole within the OpenShift Container Platform.

```
oc new-project guacamole
```

A persistent MySQL instance stores guacamole data including users and their credentials. Create the guacamole MySQL instance and then modify it to use a persistent volume. The MySQL database persists users and connection parameters within guacamole.

```
oc new-app mysql MYSQL_USER=guacamole MYSQL_PASSWORD=guacamole \
    MYSQL_DATABASE=guacamole
oc volume dc/mysql --add --name=mysql-volume-1 -t pvc \
    --claim-name=mysql-data --claim-size=1G --overwrite
```

The guacamole image includes helper scripts for database initialization. Run the guacamole image to create a database initialization script for the MySQL database. Use the oc run command to run the image with an alternative start command.

```
oc run guacamole --image=rlucentesejboss/guacamole --restart=Never \
    --command -- /opt/guacamole/bin/initdb.sh --mysql 
```

The initdb.sh command runs within a pod named guacamole. When the command completes, the MySQL initialization script will be in the container log. Put the initialization script into a SQL file and remove the pod.

```
oc logs guacamole > initdb.sql
oc delete pod guacamole
```

At this point, the MySQL pod should be fully running, but it may have restarted due to the deployment configuration change to add the persistent volume claim. Get the list of running pods to determine the pod-id for MySQL.

```
oc get pods
```

Identify the path to the MySQL client application within the pod. To do that, type the following:

```
oc rsh mysql-<pod-id>
echo $PATH | cut -d: -f1
exit
```

Use the pod-id and the executable path from the above command to initialize the guacamole database:

```
oc rsh mysql-<pod id> <exec-path>/mysql -h 127.0.0.1 -P 3306 \
    -u guacamole -pguacamole guacamole < initdb.sql
```

The above line initializes the MySQL database with all of the tables and artifacts required to support guacamole. Once the database is initialized, create an application where both guacamole and guacd are in a single pod. The additional parameters will connect guacamole to its database.

```
oc new-app rlucentesejboss/guacamole+guacamole/guacd \
    --name=holy \
    GUACAMOLE_HOME=/home/guacamole/.guacamole \
    GUACD_HOSTNAME=127.0.0.1 \
    GUACD_PORT=4822 \
    MYSQL_HOSTNAME=mysql.guacamole.svc.cluster.local \
    MYSQL_PORT=3306 \
    MYSQL_DATABASE=guacamole \
    MYSQL_USER=guacamole \
    MYSQL_PASSWORD=guacamole
```

The last thing to do is expose a route for the guacamole application.

```
oc expose service holy --port=8080 --path=/guacamole
oc logout
```

## Creating a User

Browse the the guacamole application. On the CDK, the URL is holy-guacamole.192.168.99.100.nip.io/guacamole. Make sure that the URL is appropriate for your environment. The login page for guacamole will appear. Use the default username and password of guacadmin/guacadmin.

Once logged in, go to the upper right hand corner and select "guacadmin -> Settings" in the drop down menu.

Select the "Users" tab and then click the "New User" button.

Set the username and password to whatever you desire. As an administrator, you can create multiple user accounts that can use guacamole to connect to their own instances of JBoss Developer Studio. Also, grant the permissions "Create new connections" and "Change own password". Click "Save" to add the user.

Log out of the guacamole web application.

## Building the JBDS Application

As an OCP administrator, build the JBoss Developer Studio container image and place the imagestream in the openshift namespace so that all users can access it. To limit the size of the container image, the JBDS installer file is downloaded at build time and then deleted after use.

Get the appropriate URL for the JBoss Developer Studio installer. This has been tested against version 10.4.0.GA of the installer. To get the URL, browse to https://developers.redhat.com/products/devstudio/download/.

Click the Stand-Alone download link for version 10.4.0.GA.

The web site will prompt you to log in. Use your credentials (or register if you haven't yet done so) and then cancel the download when it starts. Within the "Thank you..." box on the page, copy the link location for direct link.

Build the image and create the imagestream. Make sure to paste the direct link URL as directed in the command below.

```
oc login https://192.168.99.100:8443 -u system:admin

oc project openshift

oc new-build https://github.com/rlucente-se-jboss/jbds-via-html5 \
    --name=jbds --strategy=docker
oc cancel-build jbds-1
oc start-build jbds \
    -e JBDS_JAR=devstudio-10.4.0.GA-installer-standalone.jar \
    -e INSTALLER_URL=<direct-link-URL>
```

This will take some time to build the container image. It's possible that the download link may timeout before the build completes. If this happens, you can directly download the file and make it available to the build by running the following command in the same directory as the file:

```
python3 -m http.server 8000
```

Next, use a URL appropriate for your VM host. In my case, the direct-link-URL for the oc start-build ... command would be http://192.168.99.1:8000/devstudio-10.4.0.GA-installer-standalone.jar. Log out once the build completes.

```
oc logout
```

The above commands have added the imagestream jbds to the openshift namespace. Now any user can instantiate their own instance of JBoss Developer Studio.

## Instantiate the JBDS Container

Each user simply provisions a JBDS container instance and then grants guacamole permission to view it. Execute the commands below:

```
oc login https://192.168.99.100:8443 -u developer
oc new-project someproject
oc policy add-role-to-user view system:serviceaccount:guacamole:default
oc new-app jbds
```

## Access the JBDS Container

A developer can now access the JBoss Developer Studio application via a browser. On the CDK, the URL is holy-guacamole.192.168.99.100.nip.io/guacamole. Make sure that the URL is appropriate for your environment. When presented with the login screen, use the username/password that was created by the guacamole administrator. Once logged in, in the upper right hand corner select "username -> Settings".

Select the "Connections" tab and then click the "New Connection" button.

Set the following parameters:

* Name:         jbds
* Hostname: 	jbds.someproject.svc.cluster.local
* Port:	        5901
* Password: 	VNCPASS

Click "Save" to add the connection.

In the upper right hand corner, select "username -> jbds" to open the connection.

JBoss Developer Studio will appear within the browser window.

# Access JBoss Developer Studio without Browser

Download the VNC Viewer with the following Link: https://www.realvnc.com/en/connect/download/viewer/

Open a Console and type:
```
oc port-forward jbds-4-xr19c 8050:5901
```
where 'jbds-4-xr19c' is the running pod in 'someproject', '8050' is the open port from the outside and '5901' is the port for the VNC protocol - so the local port where it is routed to in OpenShift.

Now you can open the VNC Viewer and make a new Connection to 127.0.0.1:8050
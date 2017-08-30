# Install the CDK (Linux - automatic)

* Download the InstallFiles Folder
* Move Folder to desired installation directory
* Run init.sh
* If this doesn't work install the CDK manually

### Install the CDK (Linux - manually)
Download CDK:
* https://developers.redhat.com/products/cdk/download/
* https://access.redhat.com/documentation/en-us/red_hat_container_development_kit/3.0/html/installation_guide/installation-overview
Does BIOS Support Hardware Virtualization? (https://fedoraproject.org/wiki/Getting_started_with_virtualization)

```
lsmod | grep kvm
```

### for Intel-Processors

```
kvm
kvm_intel
```

### for AMD-Processors

```
kvm
Kvm_amd
```

If not, turn it on in BIOS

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

Check Status: systemctl status libvirtd

echo $USER

usermod -a -G libvirt $USER
```

## Installing Xhyve Driver:

```
sudo curl -L https://github.com/zchee/docker-machine-driver-xhyve/releases/download/v0.3.1/docker-machine-driver-xhyve -o /usr/local/bin/docker-machine-driver-xhyve

sudo chown root:wheel /usr/local/bin/docker-machine-driver-xhyve

sudo chmod u+s /usr/local/bin/docker-machine-driver-xhyve
```

## Installing CDK:

Create File /etc/yum/repos.d/rh-devsuite.repo:

> [rh-devsuite]
>
> name=Red Hat Developemnt Suite RPMs
>
> baseurl=file://opt/rh-devsuite-repo/
>
> gpgkey=https://www.redhat.com/security/data/a5787476.txt
>
> enabled=1
>
> gpgcheck=1

```
sudo ln -s /var/lib/cdk-minishift-3.0.0/minishift /usr/bin/minishift

minishift setup-cdk --force --default-vm-driver="kvm"

sudo ln -s /home/$(whoami)/.minishift/cache/oc/v3.5.5.8/oc /usr/bin/oc
```

### On RHEL: 

```
minishift oc-env
```

### Register VM:

```
export MINISHIFT_USERNAME=<Red_Hat_username>
export MINISHIFT_PASSWORD=<Red_Hat_password>
minishift start
```

**OR**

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

# Building Hogarama locally

1. Download the GitHub Project as zip
1. Unzip it on your machine in a desired directory
1. Navigate in the template folder

```
oc login -u system:admin
oc policy add-role-to-user system:image-pusher developer
cd /Users/ckofler/GitHub/Hogarama/template/local_openshift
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

# Installing JBoss Development Studio in OpenShift Pod


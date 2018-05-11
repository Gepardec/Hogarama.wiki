## Overview
Habarama is that part of the Hogarama Project which is responsible for collecting data and controlling gadgets, such as humidity sensors or water pumps. The main unit, which is controlling these gadgets, is a raspberry pi. Habarama uses MQTT to interconnect the raspberry pi units with Hogajama to collect data from sensors. 

In order to set up a personal Habarama to connect to our Hogarama project you will need a raspberry pi connected to the internet. A detailed guide on how to setup your personal raspberry pi to communicate with Hogajama and connect it as part of the Hogarama ecosystem follows. 

This guide is split into two parts: 
* Installing the required sensors and doing the electromechanical engineering (TBD)
* Installing an OS, configuring & installing the required software packages, setup up your raspberry to send collected data. 


## Habarama Software Setup Guide
### Installing an OS on your RaspberryPi
In general we do not want to interfere with your personal choice of Operating System that you want to use on your raspberry pi device. However, it is important to note that the current scripts expect you to run Linux on your raspberry and have only been tested with different flavors of the raspbian distribution (https://www.raspberrypi.org/downloads/raspbian/). In order to create a bootable SDCard using a raspbian distribution follow installation instruction on the link supplied above. If you choose to use a different linux distribution, please refer to an internet documentation on how to create a bootable SDCard for your chosen distro. 

IMPORTANT: 
As the deployment of software, configuration files and scripts in this tutorial is using Ansible it is necessary that you are able to connect to your raspberry pi via ssh. Using raspbian, by default the option to connect to your raspberry pi via ssh is disabled. In order to enable ssh connection insert the bootable SDCard you have created to a computer and create a ssh-marker file named “ssh” without any file extension in the root directory of said SDCard.

In order to complete the following steps for configuring your raspberry pi using ansible it is required to first connect to your raspberry using ssh at least once. This will add the raspberry’s fingerprint to the list of known hosts, which is a prerequisite for ansible to be able to connect using ssh.

### Getting ready
For your convenience we have automated the setup process to get your RaspberryPi up and running with Hogarama. We have done so using ansible in order to create a reproducable setup for everyone. It is important to note however, that our setup scripts expect your RaspberryPi device to be running a Debian Linux variant. 

Also, due to the fact that ansible is used in order to configure your RaspberryPi ansible is required on your host machine which is used to configure the raspberry. 
If you are using a Windows 10 powered machine you will need to enable and use a Linux Subsystem  in order to be able to run the commands required for setting up your raspberry pi. For detailled information on how to enable a linux subsystem on Windows 10 see (https://docs.microsoft.com/en-us/windows/wsl/install-win10). 
Following the installation of the Linux Subsystem you will need to install Ansible. (For debian based subsystem → sudo apt-get install ansible, for others see the offcial documentation on how to use that systems package installer.

### Prerequisites
* Clone the Hogarama git repository 

`git clone https://github.com/Gepardec/Hogarama`

* generate a rsa keypair and upload them to your github user

For creating and hosting your ssh keys on github please refer to the following official documentation (https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/). Note: that if you are using Windows 10 using a Linux subsystem make sure to either generate the keypair in the subsystem or - if you are using puttyGen to generate an ssh keypair - make sure that it has the correct format and copy your keys to ~/.ssh in order to have access to them in the subsystem

### Adapting the configuration files:

1) Adapting the template files to use your own ssh keys

Modify the ssh-Keys found in `$project-repository/Habarama/ansible/playbooks/raspberry/updateAuthorizedKeys.yml`

```
---
- name: Update authorized keys
 hosts: all
 vars:
   ansible_user: pi
 tasks:
 - name: Clean authorized keys
   authorized_key:
     user: pi
     state: present
     key: "{{ item }}"
     exclusive: True
   with_items:
     - https://github.com/thisIsADummy.keys < -- THIS SHOULD POINT TO YOUR GITHUB USER
 - name: Add authorized keys
   authorized_key:
     user: pi
     state: present
     key: "{{ item }}"
   with_items:
     - https://github.com/thisIsADummy.keys < -- THIS SHOULD ALSO POINT TO YOUR GITHUB USER
```
If you want to give other users access to your RaspberryPi or if you have multiple computers that need to have access to your raspberryPi and have their keys stored as a different github users add them.

2) Adapt the inventory file in order to specify the raspberry pi as target machine for the ansible scripts: 

The following file needs to be changed so it fits your configuration: `$project-repository/Habarama/ansible/hosts/template_hosts/hosts`

A template which can be used as guidance on how to modify the file can be found under `$project-repository/Habarama/example_hosts/example_raspberry_hosts`

3) Adapt the inventory file for your network configuration

The following file needs to be changed so it fits your configuration: `$project-repository/Habarama/ansible/hosts/network_setup_hosts/hosts`

A template which can be used as guidance on how to modify the file can be found under `$project-repository/Habarama/example_hosts/example_network_hosts`

4) Adapt the script found in `$project-repository/habara_setup.sh`

The following line needs to be changed so it has the correct IP set for your network configuration: 
`ansible-playbook -i ../../hosts -e host=192.168.100.139 -e @defaults/main.yml tasks/main.yml`

### Let ansible do its magic
Now that you have prepared your configuration files all you still need to do is to convert the setup script into an executable file and run it. To do so change into the project root directory and issue the following commands:

1) Making habarama_setup.sh executable
`chmod a+rx habarama_setup.sh`

2) Run the script:
`./habarama_setup.sh`

3) Wait
Now the script will configure your RaspberryPi. After the script is finished you are good to go!



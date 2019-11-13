# Packer & Vagrant

To better understand the technology behind this project, it's important to understand the role that [Packer](https://www.packer.io/) and [Vagrant](https://www.vagrantup.com/) have.

A good way to think about this is to consider what would be required to build a lab like this without any automation. The steps would look something like this:
1. Obtain ISOs for Ubuntu, Windows Server 2016, and Windows 10
2. Using Virtualbox or VMware, install the operating systems onto the VMs
3. Once the operating systems have been installed, tailor a few operating settings to your liking
4. Take a snapshot of each VM once you've tweaked the settings
5. Now that a snapshot has been created, begin installing software on each VM. In the case of Detection Lab, this includes Splunk, Active Directory Domain Services, Windows Event Forwarding, and much more.
6. Join each host to the domain and ensure networking is correctly configured.

Obviously this process is extremely time consuming and tedious to repeat. Packer and Vagrant help automate the steps of this process. 

## Packer
At a high level, **Packer** is responsible for taking an operating system ISO and JSON configuration file as input, and generating a "Box" as output. This "Box" is essentially a compressed version of a Virtual Machine. Packer allows you to automate the installation of the operating system and can make configuration changes to the operating system as well.

![Packer](https://github.com/clong/DetectionLab/blob/master/img/packer_wiki.png?raw=true)

## Vagrant
Once Packer has completed creating a Box, **Vagrant** is able to use it to further provision (or install software) on the operating system. In the case of Detection Lab, this means installing up Splunk, Active Directory, Windows Event Forwarding, Security Tooling, and much more.

![Vagrant](https://github.com/clong/DetectionLab/blob/master/img/vagrant_wiki.png?raw=true)

## Hosted Boxes
To save people time from having to create Packer boxes, pre-created boxes for Detection Lab exist on [Vagrant Cloud](https://app.vagrantup.com/detectionlab). This means that the entire Packer part of the build process can be skipped if you are comfortable using pre-built Packer boxes. Vagrant will just download the pre-built boxes directly from Vagrant Cloud and begin provisioning them.
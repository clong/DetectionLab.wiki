# Welcome to the DetectionLab wiki!

Detection Lab was designed with defenders in mind. Its primary purpose is to allow the user to quickly build a Windows domain that comes pre-loaded with security tooling and some best practices when it comes to system logging configurations. It can easily be modified to fit most needs or expanded to include additional hosts.

Read more about Detection Lab on Medium here: https://medium.com/@clong/introducing-detection-lab-61db34bed6ae

NOTE: This lab has not been hardened in any way and runs with default vagrant credentials. Please do not connect or bridge it to any networks you care about. This lab is deliberately designed to be insecure; the primary purpose of it is to provide visibility and introspection into each host.

## System requirements

Currently, Detection Lab can be deployed on Windows, MacOS, and Linux operating systems. The requirements are as follows:
* MacOS, Windows, or Linux
* VirtualBox or VMware Fusion/Workstation (with a non-trial license)
  * Note: If using VMware, a [$79 Vagrant integration license](https://www.vagrantup.com/vmware/index.html#buy-now) is required
* 55GB+ of free disk space
* 16GB+ of RAM
* Packer 1.3.2 or newer (only required if building your own boxes)
* Vagrant 2.2.2 or newer

## Deployment options

At this time, the following deployment options exist:
* Virtualbox
* VMware Workstation/Fusion
* AWS using a supplied Terraform configuration
* ESXi by manually copying provisioned VMs using VMware Workstation/Fusion

It is a goal of this project to support the following deployment options in the future:
* ESXi
* Azure
* Qemu

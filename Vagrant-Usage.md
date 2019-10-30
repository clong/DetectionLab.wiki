# Vagrant Usage

It's easiest to think of Vagrant as a command-line wrapper for interacting with Virtualbox and VMware. When running Vagrant commands, **you muse be in a directory containing a Vagrantfile** otherwise you will receive the following error: 

`A Vagrant environment or target machine is required to run this command.`

## Setting a default provider
If you happen to have both Virtualbox and VMware Workstation/Fusion installed, it may be helpful to set the [VAGRANT_DEFAULT_PROVIDER](https://www.vagrantup.com/docs/providers/default.html) environment variable to either `vmware_desktop` or `virtualbox`.

## Basic Vagrant Usage 
**All commands must be run from the "DetectionLab/Vagrant" folder**

* Bring up all Detection Lab hosts: `vagrant up --provider=virtualbox`
* Bring up a specific host: `vagrant up <hostname>`
* Restart a specific host: `vagrant reload <hostname>`
* Restart a specific host and re-run the provision process: `vagrant reload <hostname> --provision`
* Destroy a specific host: `vagrant destroy <hostname>`
* Destroy the entire Detection Lab environment: `vagrant destroy` (Adding -f forces it without a prompt)
* SSH into a host (only works with Logger): `vagrant ssh logger`
* Run a WinRM command on a host (only works with DC, WEF, and WIN10): `vagrant winrm --command hostname --shell powershell win10`
* Check the status of each host: `vagrant status`
* Suspend the lab environment: `vagrant suspend`
* Resume the lab environment: `vagrant resume`


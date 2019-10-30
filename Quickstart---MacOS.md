# Quickstart - MacOS

## Supported Provisioners
* A licensed copy of VMware Fusion
  * The [VMWare Desktop Vagrant plugin](https://www.vagrantup.com/vmware/#buy-now) is $79 and is required to use Vagrant with VMware. 
  * Install it with `vagrant plugin install vagrant-vmware-desktop`.
  * License it with `vagrant plugin license vagrant-vmware-desktop <path_to_.lic>`.
  * Additionally, the [Vagrant VMware Utility](https://www.vagrantup.com/docs/vmware/vagrant-vmware-utility.html) must also be installed
* Virtualbox

## Additional Required Software
* Packer (not required if using hosted Boxes - click [here](https://github.com/clong/DetectionLab/wiki/Packer-&-Vagrant#hosted-boxes) for more info)
* Vagrant

## Quickstart instructions
1. Ensure the prerequisites listed above are installed and that you meet the [system requirements](https://github.com/clong/DetectionLab/wiki#system-requirements)
2. Clone the DetectionLab repo to your filesystem: `git clone https://github.com/clong/DetectionLab.git`
3. Using a terminal, navigate to the DetectionLab repository
4. At this point, you will need to make a decision about how you want to build the lab. There are 3 options.

### 1. Full build from scratch
**Expected time to completion: 3-5 hours**

`user@computer: ~/DetectionLab$ ./build.sh <virtualbox|vmware_desktop>`

This is the most time consuming way to build DetectionLab, but allows for the most customization. You should only choose this option if you don't trust the pre-built boxes, have a slow internet connection, or want to make changes to the base operating system image (box).

The full build will do the following:
* Download the operating system ISOs 
* Use Packer to create a Windows Server 2016 box
* Use Packer to create a Windows 10 box
* Use Vagrant to provision the logger, DC, WEF, and WIN10 hosts

### 2. Vagrant-only build
**Expected time to completion: 90-120 minutes**

`user@computer: ~/DetectionLab$ ./build.sh <virtualbox|vmware_desktop> --vagrant-only`

This is the fastest way to build DetectionLab locally, but assumes you have a decent internet connection. You should generally choose this option if you trust the use of the pre-built boxes hosted on Vagrant Cloud.

The Vagrant-only build will do the following:
* Download the pre-built boxes from Vagrant Cloud
* Use Vagrant to provision the logger, DC, WEF, and WIN10 hosts

### 3. Packer-only build
**Expected time to completion: 2-3 hours**

`user@computer: ~/DetectionLab$ ./build.sh <virtualbox|vmware_desktop> --packer-only`

In general, this option should just be used for debugging the Packer builds and is unlikely to be useful for users looking to build Detection Lab.

The Packer-only build will do the following:
* Download the operating system ISOs 
* Use Packer to create a Windows Server 2016 box
* Use Packer to create a Windows 10 box

## Bypassing the build script
If you're comfortable bypassing all of the pre-build checks, you can also interact with Vagrant directly. Navigate to the `DetectionLab/Vagrant` folder, run `vagrant status` to ensure everything is ok, and run `vagrant up` to begin the provisioning process.

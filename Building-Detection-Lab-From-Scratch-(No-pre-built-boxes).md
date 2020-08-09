# Building DetectionLab from Scratch 

1. Determine which Vagrant provider you want to use. Current supported providers are:

  - Virtualbox
  - VMware Workstation & Fusion
    - Note: Virtualbox is free, the [VMWare Desktop Vagrant plugin](https://www.vagrantup.com/vmware/#buy-now) is $80 and is required to use Vagrant with VMware.

By using this method, you will be building the Vagrant boxes yourself using Packer. This method will take ~1 hour to build the boxes and another ~90-120 minutes to provision them for a total of **2-3 hours**.

2. `cd` to the `DetectionLab/Packer` directory and build the Windows 10 and Windows Server 2016 boxes using the commands below. Each build will take about 1 hour. You can run these commands in parallel in separate terminal windows:

```
$ cd DetectionLab/Packer
$ packer build --only=[vmware|virtualbox]-iso windows_10.json
$ packer build --only=[vmware|virtualbox]-iso windows_2016.json
```

3. Once both boxes have built successfully, move the resulting boxes (.box files) in the Packer folder to the Boxes folder:

    `mv *.box ../Boxes`

4. `cd` into the `DetectionLab/Vagrant` directory and edit `Vagrantfile`. Change the lines `cfg.vm.box = "detectionlab/win2016"` and `cfg.vm.box = "detectionlab/win10` to `cfg.vm.box = "../Boxes/windows_2016_<provider>.box"` and "`cfg.vm.box = "../Boxes/windows_10_<provider>.box"` respectively. `<provider>` should be either "virtualbox" or "vmware".

5. Install the Vagrant-Reload plugin: `vagrant plugin install vagrant-reload`

6. **VMware Only:**  
  * [Buy a license](https://www.vagrantup.com/vmware/index.html#buy-now) for the VMware plugin
  * Install it with `vagrant plugin install vagrant-vmware-desktop`.
  * License it with `vagrant plugin license vagrant-vmware-desktop <path_to_.lic>`.
  * Download and install the VMware Vagrant utility: https://www.vagrantup.com/vmware/downloads.html

7. Ensure you are in the `DetectionLab/Vagrant` folder and run `vagrant up`. If you encounter any issues, please open an issue on GitHub.

8. View this wiki page once the lab is finished provisioning for lab credentials and tool locations: https://github.com/clong/DetectionLab/wiki/Lab-Information-&-Credentials
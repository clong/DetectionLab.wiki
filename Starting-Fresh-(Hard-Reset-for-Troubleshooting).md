# Starting Fresh

If you find yourself stuck while trying to troubleshoot DetectionLab and want to start from a clean slate, here's what you should do (inspired by [Issue #371](https://github.com/clong/DetectionLab/issues/371)):

**Vagrant**
1. Using a terminal, navigate to `DetectionLab/Vagrant` and run the following commands:
  - `vagrant status`
    - You should see output similar to this if Vagrant is functioning correctly: 
```
Current machine states:

logger                    suspended (vmware_desktop)
dc                        not created (vmware_desktop)
wef                       not created (vmware_desktop)
win10                     not created (vmware_desktop)

This environment represents multiple VMs. The VMs are all listed
above with their current state. For more information about a specific
VM, run `vagrant status NAME`.
```
  - `vagrant destroy -f` - This will remove all vagrant VMs that have been created
  - `rm -rf .vagrant` - This will remove the Vagrant metadata files 
  - `vagrant box remove detectionlab/win10`
  - `vagrant box remove detectionlab/win2016`
  - `vagrant box remove bento/ubuntu-18.04`

---

**Box Cleanup**
1. Delete all files inside `DetectionLab/Boxes` if they exist

---

**Git**
1. From the DetectionLab folder, run `git reset --hard origin/master`
2. After that completes, run `git pull` to  bring down any new changes since your last pull
3. If either step 1 or 2 fails, simply re-clone the repo from Github


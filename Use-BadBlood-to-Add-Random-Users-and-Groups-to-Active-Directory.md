# Use BadBlood to Add Random Users and Groups to Active Directory

DetectionLab comes pre-loaded with a bunch of fun tools, one of which is called [BadBlood](https://github.com/davidprowe/BadBlood)

If you'd like to populate active directory with a bunch of randomized users and groups, simply do the following:

1. Open a Powershell console with Administrator rights, then run:
```
cd c:\Tools\BadBlood\BadBlood-master
.\Invoke-BadBlood.ps1
```
It will prompt you for confirmation, then begin adding users and groups!


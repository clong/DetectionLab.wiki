# Install the Splunk Boss of the SOC (BOTS) Dataset(s)

DetectionLab includes scripts to install BOTSv2 and BOTSv3 datasets and all of their recommended apps.

## Installation

From the logger host, simply run `/vagrant/scripts/install-botsv2.sh` or `/vagrant/scripts/install-botsv3.sh`

If for some reason those files aren't available, you can access them directly in Github: 
* [install-botsv2.sh](https://github.com/clong/DetectionLab/blob/master/Vagrant/scripts/install-botsv2.sh)
* [install-botsv3.sh](https://github.com/clong/DetectionLab/blob/master/Vagrant/scripts/install-botsv3.sh)

Once installed, you can query the data in Splunk with:
`index=botsv3 earliest=0` 

NOTE: I recommend bumping the RAM on logger to 8GB+ if you can. Life gets really bad when logger uses 4GB of memory and starts paging to disk :(

## Further Reading
Read more about the BOTSv2 and BOTSv3 datasets here: https://github.com/splunk/securitydatasets 
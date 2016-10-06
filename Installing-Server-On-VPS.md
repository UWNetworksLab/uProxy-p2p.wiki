#Operating System
## Debian / Ubuntu /
### Switch To Root
`sudo su`
### Changing Directory
`cd /`
### Configure
`dpkg --configure -a`
### Getting Update And Upgrade
`apt-get update && sudo apt-get upgrade -y`
### Fixing Broken Dependence
`apt-get install -f`
### Installing Essential Packages
`sudo apt-get install build-essential -y`
### Installing Dig
`sudo apt-get install dnsutils -y`
### Installing Screen
`sudo apt-get install screen -y`
### Auto Remove Unused Dependence
`apt-get autoremove`
### Installing uProxy
`curl https://raw.githubusercontent.com/uProxy/uproxy-docker/master/install-cloud.sh | sh`

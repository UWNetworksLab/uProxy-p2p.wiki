<p>Switch To Root </p>
`sudo su`
<p> Changing Directory </p>
`cd /`
<p> Installing Updates / Upgrade</p>
#Configure
`dpkg --configure -a`
#Getting Update And Upgrade
`apt-get update && sudo apt-get upgrade -y`
#Fixing Broken Dependence
`apt-get install -f`
<p> Installing Essential Packages </p>
`sudo apt-get install build-essential -y`
<p> Installing Dig </p>
`sudo apt-get install dnsutils -y`
<p> Installing Screen </p>
`sudo apt-get install screen -y`
<p> Installing uProxy </p>
`curl https://raw.githubusercontent.com/uProxy/uproxy-docker/master/install-cloud.sh | sh`

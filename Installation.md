# Installing uProxy for Chrome from GitHub

Typically, uProxy for Chrome is installed through the [Chrome Web Store](https://chrome.google.com/webstore/detail/uproxy-part-1-of-2/pjpcdnccaekokkkeheolmpkfifcbibnj), or from the [uproxy.org/install](https://www.uproxy.org/install) page, which just connects to the Chrome Web Store under the hood. For many users this works fine, but since the Chrome Web Store is blocked in some parts of the world, this does not always work for everyone.

If this affects you, our first recommendation is to try [uProxy for Firefox](https://addons.mozilla.org/en-us/firefox/addon/uproxy-firefox/). Since the Firefox Add-ons Site is accessible to more people around the world, there's a good chance this will work for you. All you have to do to install uProxy for Firefox is open [uproxy.org/install](https://www.uproxy.org/install) or [https://addons.mozilla.org/en-us/firefox/addon/uproxy-firefox/](https://addons.mozilla.org/en-us/firefox/addon/uproxy-firefox/) from within Firefox and click the "Install" button. If you do not yet have Firefox installed, you can get it from [https://www.mozilla.org/firefox](https://www.mozilla.org/firefox).

Alternatively, as long as GitHub.com remains accessible, you can install uProxy for Chrome through GitHub rather than through the Chrome Web Store. However, the installation process for this is much more complicated, and more importantly, when installed this way, Chrome will not be able to automatically keep uProxy updated to the latest version. Because we release significantly improved versions of uProxy often, we strongly recommend trying uProxy for Firefox before resorting to installing uProxy via GitHub. When uProxy is installed through your browser's official extension site, i.e. the Firefox Add-ons Site or the Chrome Web Store, your browser will be able to keep uProxy up-to-date (along with any other extensions you have installed), as long as it can connect to the extension site. (This happens in the background while your browser is running.)

If you'd still like to install uProxy for Chrome via GitHub, please follow these instructions:

1. Go to https://github.com/uProxy/uproxy/releases/latest
1. Under **Downloads**, choose **uProxy-chrome.zip**.
1. Once you've downloaded the zip file, locate it and unzip it. A single folder called "chrome" will be unzipped. Take note of its location.
1. Back in Chrome, type chrome://extensions/ into the url bar and press Enter.
1. Look for the **Developer mode** checkbox at the top-right, and make sure it's checked (by default it is not).
1. Click the **Load unpacked extension...** button that is now shown. A file chooser dialog should appear that says "Select the extension directory".
1. Locate the "chrome" folder you unzipped earlier, and go into it. There will be two folders inside it, one named "app" and the other named "extension". Highlight the "extension" folder and then click "Select".
1. uProxy will start and its window will pop up with the message, "You're almost ready to use uProxy! Download and enable part 2 of uProxy to get started." ***Instead of clicking NEXT, just close this window.*** (Clicking NEXT will try to download part 2 from the Chrome Web Store, which is blocked, and which you've already downloaded anyway.)
1. Click the **Load unpacked extension...** button again.
1. This time, choose the "app" folder from inside the "chrome" folder you unzipped earlier.
1. Now you should have uProxy fully installed. You should see the uProxy extension icon next to the url bar in Chrome, which you can click to start using it.
1. Don't forget to check https://github.com/uProxy/uproxy/releases/latest regularly to see if a new version of uProxy is available, as Chrome will not be able to keep uProxy up-to-date automatically when installed via GitHub.

Hope this helps, and if you have any trouble, as always, please feel free to [let us know](https://www.uproxy.org/discuss.html).


#Operating System
## Debian / Ubuntu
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


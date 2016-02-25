# Installing uProxy for Chrome from GitHub

Typically, uProxy for Chrome is installed through the [Chrome Web Store](https://chrome.google.com/webstore/detail/uproxy-part-1-of-2/pjpcdnccaekokkkeheolmpkfifcbibnj), or from the [uproxy.org/install](https://www.uproxy.org/install) page, which just connects to the Chrome Web Store under the hood.

For many users, this works fine, but since the Chrome Web Store is blocked in some parts of the world, unfortunately this does not work for everyone.

Fortunately, however, a workaround is possible: as long as GitHub.com remains accessible, you can install uProxy for Chrome through GitHub, rather than through the Chrome Web Store.

The steps for installing from GitHub are different, so if you need to install from GitHub, please follow these instructions:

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

If you have any trouble installing uProxy for Chrome, please feel free to [let us know](https://www.uproxy.org/discuss.html).

You can also try uProxy for Firefox. Since the Firefox Add-ons Site is accessible to more people around the world, all you have to do to install uProxy for Firefox is open [uproxy.org/install](https://www.uproxy.org/install) (or https://addons.mozilla.org/en-us/firefox/addon/uproxy-firefox/) from within Firefox and click the "Install" button.
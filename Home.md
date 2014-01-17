# Mosh for Chrome

  Find the app in the Chrome Web Store [here](https://chrome.google.com/webstore/detail/mosh-client/ooiklbnjmhbcgemelgfhaeaocllobloj).

### Key-based ssh Authentication

  To use an ssh key to authenticate, currently you must "side-load" the key using the Javascript console. It will stay loaded in the browser's local storage (not synced) permanently, so this is a one-time operation. Currently you are limited to only one key. It is recommended to use a key hardened with a passphrase.

  First, you need to get the Javascript console open for the Mosh app. Visit `chrome://extensions`, and turn on "Developer mode". Find Mosh in the list, and launch it. You should see a `mosh_client.html` link; if you don't, refresh the extensions page. Click that link to bring up the Developer Tools, then click "Console".

  Second, find your private key, and run this command to put it in a form suitable for Javascript:

    $ sed -e 's/$/\\n\\/' < PATH_TO_PRIVATE_KEY

  Disclaimer: Copying sensitive data into your clipboard may not be the best security practice.

  That said, copy this to your clipboard (or find another way), carefully omitting the last backslash, then enter this command into the console:

    > ssh_key = "[PASTE HERE]"

  Your key is likely large, so this will be a lot of text. Be sure to type both the starting and ending quotes. Now run this command to store this permanently:

    > chrome.storage.local.set({"ssh_key": ssh_key}, function() { console.log("ok"); })

  This should print "ok" to the console; if it does not, you did something wrong.

  You may now close all the windows you opened. When you run the app normally, and use ssh mode, it will first try to use your key. If the key fails, it will try another authentication mode. If you don't want to use your key, just hit `Enter` at the "Passphrase" prompt.
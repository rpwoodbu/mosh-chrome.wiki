For anything this document doesn't cover, see the [[FAQ]].

## Setup

Mosh for Chrome depends on the server having `mosh` installed. See http://mosh.mit.edu for instructions on doing that. You should then be able to use Mosh for Chrome easily.

## Connecting

Mosh for Chrome, like the upstream `mosh` program, uses `ssh` to setup the connection. Just fill in the fields, and an `ssh` connection will be made to the server. This is to establish trust, start `mosh-server`, and get the encryption key. Key-based auth is available, but a bit complicated to setup; see [[Key-based ssh Authentication]] for instructions.

## Connecting manually

Should you need to setup the connection manually, choose `manual` mode. Then manually login to the remote machine (using some other app) and run `mosh-server`. It will print the key and the port number; enter those into this form, as well as the IP address or hostname of the remote machine, and click `Connect`. `mosh-server` gives you about a minute to do this before giving up and exiting. You can close your manual login session once `mosh-server` is running.

## Simultaneous sessions

You can connect to more than one server at a time, or even connect multiple times to the same server. To start a new session, either launch the app again, or on Chrome OS, right-click the icon in the "shelf" (usually on the bottom) and select `New session`.

## Copy/Paste

To copy, simply highlight text; it will automatically be placed in your clipboard. To paste, use `Ctrl-Shift-V` (or `Command-V` on the Mac), `Shift-Insert`, or right-click. (NB: Right-clicking is known not to work on Windows.) See the `hterm` [FAQ](http://git.chromium.org/gitweb/?p=chromiumos/platform/assets.git;a=blob;f=chromeapps/nassh/doc/faq.txt) for more information.
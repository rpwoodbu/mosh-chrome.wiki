### What is Mosh for Chrome?

Mosh for Chrome is a port of [Mosh](http://mosh.mit.edu), the mobile shell, that works in Chrome, and especially Chrome OS (i.e., Chromebooks, Chromeboxen). In short, Mosh allows you to keep a shell session working and usable even under bad networking conditions (see the [Mosh](http://mosh.mit.edu) website for details). This is especially useful in a web-centric environment (i.e., Chrome OS), where there's an expectation that you can put your machine in standby without worrying about what you're currently doing. Mosh easily tolerates losing connection to the server for long periods of time, and even switching to another network.

### How do I use Mosh for Chrome?

You need to have the `mosh-server` installed on the remote machine, which is the very same `mosh-server` as used by the regular [Mosh](http://mosh.mit.edu). If you get the regular Mosh working on your server, Mosh for Chrome should work just the same. The `mosh-server` does not run as a daemon, but rather is normally started by Mosh for Chrome by connecting first via ssh; this ssh connection is closed as soon as the `mosh-server` is started.

### How do I authenticate with an ssh key?

See [[Key-based ssh Authentication]].

### How do I use an SSH agent so I don't have to type in my encrypted private key's password every time?

Unfortunately, Mosh for Chrome does not currently support this. Please see [Issue #78](/rpwoodbu/mosh-chrome/issues/78) for a discussion on this topic. As a workaround, you can use an unencrypted private key, but this obviously has security drawbacks.

### Why doesn't Unicode / wide-character input work?

If you type or paste in something like 日本語, and it comes back as a bunch of � (or just blank), then you need to go into "Preferences" and set `send-encoding` to `utf-8` (found under the heading "Encoding").

Before v0.4.4, Mosh for Chrome forced `send-encoding` to `raw`, which was necessary at the time to make Unicode input work (possibly to work around a terminal emulator bug). In the interim, the behavior of the third-party terminal emulator has changed, making `raw` no longer solve this problem. The default value of `utf-8` now works fine, so as of v0.4.4, Mosh for Chrome simply leaves this setting alone. This means that new Mosh for Chrome users will get `utf-8`, but existing ones will still be set to `raw` as this setting is persisted by the terminal emulator. For rationale as to why this isn't automatically fixed for existing users, see [Issue #135](https://github.com/rpwoodbu/mosh-chrome/issues/135).

### How do I scroll?

[Mosh](http://mosh.mit.edu) does not support scrolling. This is not a limitation of Mosh for Chrome, but a limitation of [Mosh](http://mosh.mit.edu) itself. It has to do with the fact that [Mosh](http://mosh.mit.edu) may not send intermediate terminal changes to the client, especially over poor connections (that's kinda the point), so the client simply may not have the data for the scrollback buffer.

The best way to work around this problem is to use [Mosh](http://mosh.mit.edu) in conjunction with programs such as `screen` or [`tmux`](http://tmux.github.io/), which have their own server-side scrollback buffers. These programs also serve to preserve your shell sessions in the event that your [Mosh](http://mosh.mit.edu) session is lost (e.g., your client machine crashes), so their use is highly recommended.

### How can I change the way the terminal looks (font, color, etc.)?

Many options are available under `Preferences`. Mosh for Chrome uses the same hterm Javascript terminal emulator as does the famous [Secure Shell](https://chrome.google.com/webstore/detail/secure-shell/pnhechapfaindjhompbnflcldabbghjo) app. To understand some of the preferences,  search [their FAQ](https://chromium.googlesource.com/apps/libapps/+/master/nassh/doc/faq.txt) for "How do I set terminal preferences". If the preference you want to change isn't in under `Preferences`, you can hack your way into it by opening the Javascript console. There are example commands in the hterm FAQ; replace `term_` with `mosh_client_.io.terminal_`.

(If you need to open the Javascript console: Go to `chrome://extensions` and click `Developer mode`. Then find Mosh on the page, and while Mosh is running and connected, click `mosh_window.html`. That will pop up the developer tools; there click `Console`.)

**Pro tip!** If you want to use your window manager's key bindings (e.g, 'Alt-minus' on Chrome OS to minimize), set `alt-sends-what` to `browser-key`.

You can also experiment with custom terminal init strings. This one has to be done in the `mosh_client.html` JS console. For instance:

    chrome.storage.sync.set({"term_init_string": "\x1b[?1005h\x1b[?1002h" }, function() { console.log("ok"); });

This will enable UTF8 mouse codes to be sent from the terminal. This is hacky, but nice for
experimentation. To remove the init string:

    chrome.storage.sync.remove("term_init_string", function() { console.log("ok"); });

These settings sync across devices, so you only have to go through this pain once.

### How does it work?

Mosh for Chrome uses Chrome's "Packaged App" mode to gain UDP abilities, necessary for the Mosh protocol. It also uses Chrome's [Native Client](https://developers.google.com/native-client) (aka "NaCl") to run the actual Mosh C++ code in the browser natively. This means that it is easy to track changes and enhancements to the upstream Mosh project, as this is more of a port, and not another implementation. Specifically, it uses [Portable Native Client](https://developers.google.com/native-client/dev/nacl-and-pnacl) (aka "PNaCl") to build a portable binary that works on any architecture. The program runs in the Native Client sandbox, so just like any other web page, it does not have access to data outside the app, with the exception of being able to make arbitrary network connections. It gains the ability to make arbitrary connections by requesting permission to do so, which you will see when you first install the app.

### How can I get involved with the project?

Please submit GitHub issues and make GitHub pull requests! The `README.md` file in the project has details on how to build and run the app. It is fairly straightforward, as very few external dependencies are required. Also check out the [[Code Walk]].
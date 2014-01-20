The Mosh for Chrome code is essentially a [NaCl](https://developers.google.com/native-client/dev/overview) wrapper around the upstream [Mosh](http://mit.mosh.edu) code. Much effort was made to avoid editing the upstream Mosh code, so that tracking changes will be easy. The only I/O available to NaCl apps is via the [Pepper API](https://developers.google.com/native-client/dev/peppercpp/), so Mosh for Chrome wraps the POSIX-style calls to make them work through Pepper.

While there is already a NaCl wrapper for POSIX I/O, it did not include UDP support (which is fairly new for Chrome Apps). Mosh for Chrome implements its own POSIX I/O wrapper, which surely isn't as complete as the usual one, but does include all the functionality required for both Mosh and libssh.

The code is fairly self-documenting. Use this wiki page to get your bearings, then you should be able to make sense of most of it. The header files contain most of the documentation.

## Dependencies

Mosh for Chrome mostly downloads its own dependencies, but there are a few exceptions:

  * bash
  * make
  * automake/autoconf
  * cmake

Note that a compiler is not in that list. That is part of the NaCl SDK. Here's a partial list of external dependencies that the build script downloads:

  * Mosh
  * NaCl SDK
  * naclports (includes zlib, openssl, ncurses, and more)
  * [libssh](http://www.libssh.org/) (ssh is only used during session setup)
  * hterm (Javascript terminal emulator)

## File Hierarchy

Here are some highlights in the directory tree:

 * `build.sh` - The build script that does all the heavy lifting.
 * `deps/` - External git repos that are needed to build Mosh for Chrome. These include the upstream Mosh repo, and the hterm Javascript terminal emulator. These are git submodules.
 * `src/` - All the source to Mosh for Chrome.
 * `build/` - This is not in the repo, but is created by the build script, and contains lots of intermediate build data, including things downloaded by the build script (e.g., the SDK).
 * `src/Makefile` - The Makefile that builds the Mosh for Chrome part after the dependencies are build, and links everything together to produce the final app.
 * `src/include/` - This has some rather hacky header files for making dependencies build. This is not part of the main Mosh for Chrome codebase, per se.
 * `src/mosh_nacl.cc` - This is the main entry point to Mosh for Chrome. It includes all the logic which really makes the app, including the ssh session setup code, and the communication between Mosh and hterm.
 * `src/pepper_wrapper.{cc,h}` - This contains a bunch of stub functions for making POSIX I/O direct into our POSIX emulation code.
 * `src/pepper_posix*` - All these files implement the POSIX I/O emulation at a high level. They are the "impedance matching" between the POSIX blocking calls (including `select()`) and the Javascript-style asynchronous callback style that the Pepper API uses. These files really stand on their own, and may be broken out into a separate project at some point.
 * `src/ssh.{cc,h}` - This is a C++ API to libssh. The one libssh comes with is weak. It also stands on its own and could be separated.
 * `src/app/` - All the files that make up the distributable app. The `build.sh` and `Makefile` will dump more things in here. This directory can be side-loaded into your browser as an "unpacked extension" under `chrome://extensions`. There will also be a ZIP file in here which is what is uploaded to the Chrome Web Store.
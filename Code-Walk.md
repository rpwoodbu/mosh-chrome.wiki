The Mosh for Chrome code is essentially a [NaCl](https://developers.google.com/native-client/dev/overview) wrapper around the upstream [Mosh](http://mit.mosh.edu) code. Much effort was made to avoid editing the upstream Mosh code, so that tracking changes will be easy. The only I/O available to NaCl apps is via the [Pepper API](https://developers.google.com/native-client/dev/peppercpp/), so Mosh for Chrome wraps the POSIX-style calls to make them work through Pepper.

While there is already a NaCl wrapper for POSIX I/O, it did not include UDP support (which was fairly new for Chrome Apps when this project started). Mosh for Chrome implements its own POSIX I/O wrapper, which surely isn't as complete as the usual one, but does include all the functionality required for both Mosh and libssh.

The code is fairly self-documenting. Use this wiki page to get your bearings, then you should be able to make sense of most of it. The header files contain most of the documentation.

## Dependencies

Mosh for Chrome is built using [Bazel](http://www.bazel.io/). This build system has the first-class ability to download dependencies. This makes building Mosh for Chrome very straightforward. For further convenience, there's a `build.sh` script which will run Bazel for you with the right arguments. Bazel is very easy to install; the project has a Debian package and a PPA. The only downside is that it requires Java (sorry).

Ubuntu and Bazel are seriously the only dependencies you must install yourself. For interest's sake, here's a partial list of dependencies that Bazel will get for you:

  * Mosh
  * NaCl SDK: Compiler toolchain and standard libraries
  * Prebuilt libraries from webports, a collection of common libraries made to work with NaCl. Includes:
    * zlib
    * openssl
    * ncurses
    * ...and more
  * libapps: Provides hterm (Javascript terminal emulator)
  * libssh: C API for making SSH connections
  * io_bazel: The Bazel project itself, which gives us convenient access to an already-Bazelified build of Protocol Buffers.

For a complete list of dependencies, read the `WORKSPACE` file.

## File Hierarchy

Here are some highlights in the directory tree:

 * `build.sh` - The build script that wraps the Bazel invocation. Doesn't do any real work.
 * `WORKSPACE` - Defines all the external dependencies that Bazel will download.
 * `CROSSTOOL` - Teaches Bazel how to use the PNaCl Clang compiler that it downloads with the NaCl SDK.
 * `BUILD` - The Bazel BUILD file. It is kinda like a Makefile, but much higher-level. You will find BUILD files in several directories.
 * `external_builds/` - Bazel BUILD files for non-Bazelized external dependencies (which is almost all of them).
 * `mosh_app/` - The Javascript and HTML source for the Chrome App, plus other goo that makes up a Chrome App package. This provides the UI and invokes the NaCl binary from `mosh_nacl/`.
 * `mosh_nacl/` - The source to the NaCl binary which provides Mosh and the SSH-based connection initiation.
 * `mosh_nacl/mosh_nacl.{cc.h}` - This is the main entry point to Mosh for Chrome. It includes all the logic which really makes the app, especially the communication between Mosh and hterm.
 * `mosh_nacl/pepper_wrapper.{cc,h}` - This contains a bunch of stub functions for making POSIX I/O direct into our POSIX emulation code.
 * `mosh_nacl/pepper_posix*` - All these files implement the POSIX I/O emulation at a high level. They are the "impedance matching" between the POSIX blocking calls (including `select()`) and the Javascript-style asynchronous callback style that the Pepper API uses. These files really stand on their own, and may be broken out into a separate project at some point.
 * `mosh_nacl/ssh.{cc,h}` - This is a C++ API to libssh. The one libssh comes with is weak. It also stands on its own and could be separated.
 * `mosh_nacl/ssh_login.{cc,h}` - This implements the SSH session setup code.
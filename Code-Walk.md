The Mosh for Chrome code is essentially a [NaCl](https://developers.google.com/native-client/dev/overview) wrapper around the upstream [Mosh](http://mit.mosh.edu) code. Much effort was made to avoid editing the upstream Mosh code, so that tracking changes will be easy. The only I/O available to NaCl apps is via the [Pepper API](https://developers.google.com/native-client/dev/peppercpp/), so Mosh for Chrome wraps the POSIX-style calls to make them work through Pepper.

While there is already a NaCl wrapper for POSIX I/O, it did not include UDP support (which was fairly new for Chrome Apps when this project started). Mosh for Chrome implements its own POSIX I/O wrapper, which surely isn't as complete as the usual one, but does include all the functionality required for both Mosh and libssh.

The code is fairly self-documenting. Use this wiki page to get your bearings, then you should be able to make sense of most of it. The header files contain most of the documentation.

## Dependencies

You need these to build Mosh for Chrome:

  * [Ubuntu](http://www.ubuntu.com/) 14.04.4 LTS "Trusty" (may work on another Ubuntu version; not tested)
  * [Bazel](http://www.bazel.io/)

These are seriously the only things required to build Mosh for Chrome. Bazel is the build system used by this project. For more about Bazel, see the section on Bazel on this page.

Ubuntu and Bazel are seriously the only dependencies you must install yourself. 

For interest's sake, here's a partial list of dependencies that Bazel will get for you:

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

 * `build.sh` - The build script that wraps the Bazel invocation. Doesn't do any real work, but you'll have a better time using this than invoking Bazel directly.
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

## Bazel

Mosh for Chrome is built using [Bazel](http://www.bazel.io/). Bazel, pronounced "BAY-zel" (like the herb in US English), is Google's own build tool which was recently open sourced. The build "system" that Mosh for Chrome used in the past -- a messy build script and a messier Makefile -- needed to be replaced. It was fragile and hard to maintain, and was not capable of doing incremental builds (at least not reliably). This made the development cycle painful.

Bazel has desirable properties for this project:

  * **First-class ability to download and build dependencies.** Mosh for Chrome is essentially being cross-compiled, making the local system's libraries useless. Lots of dependencies need to be gotten. The old `build.sh` did that, somewhat poorly: If you updated a downloaded dependency, you'd better scrap the whole `build/` directory and start over. Bazel doesn't have this problem, because...
  * **Efficient and provably correct incremental builds.** Bazel builds in "sandboxes" which prevent undeclared dependencies from being accessible from code being built. This ensures that Bazel has a reliable dependency graph. Bazel also looks not at timestamps but at the content of build outputs to determine if targets need to be rebuilt. This means that you might, e.g., change the name of a local variable, and Bazel will build that one target, then realize the optimized binary output didn't change, and not bother to build anything else, declaring the build to be up-to-date already.

Bazel has many other desirable properties, but these were the areas most in need of improvement. The only downside to Bazel is that it requires Java (sorry).

In order to insulate contributors from having to learn a new build system, there is a `build.sh` script. But unlike the old one, it does no real "work"; it just composes the Bazel command to run to produce the app.
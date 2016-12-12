Python will eventually be one of the primary languages for writing userspace applications for ToaruOS, but building it is a little involved right now.

1. **Install Python 3.6 on your host.** Python 3.6 is (as of writing) a release candidate, so you won't be finding it in your package manager's repositories. Install it from source, preferably from the RC release tarball. Cross-compiling Python requires a host installation of the version you are currently trying to cross-compile, so just having an older Python 3 won't suffice.
2. **Have a working Toaru toolchain.** You need the toolchain to cross-compile Python, obviously. Remember if you're trying to build CDs, you want your toolchain to be installed to its own build environment and then sourced.
3. **Do a first-pass build of ToaruOS.** Python depends on `libtoaru-dlfcn.so` to resolve symbols for `ldopen`, and this library is built is part of the userspace build. The library itself only exists to ensure those symbols resolve - the actual definitions live inside the loader. Python will also want the shared libc and libm - building the whole userspace will satisfy this, but you can also just build `hdd/usr/lib/lib{c,m,taoru-dlfcn}.so` if you wish. 
4. **Build Python!** Use `toolchain/install-python.sh`. This will clone the Toaru fork of Python 3.6, build it, and do some additional cleanup (including installing symlinks, removing static libraries, removing some broken/unused modules...)
5. **Build a final ToaruOS image.** If you are building a development harddisk, be sure to `make clean-disk` to rebuild the disk image, as the Python installation will not trigger the Makefile to rebuild it. For CDs, just `make cdrom` again.

If you are building in the context of a CD, you can run `make cdrom` for the initial build step. You'll want to run `toolchain/install-python.sh` within the context of your CD build directory to ensure that everything is installed correctly. To make sure you have the headers for Python, you'll also need to install it in your actual toolchain sysroot as well, or copy the headers from one to the other.

If everything goes well, you should have a working Python 3.6.

To test your setup against some ToaruOS libraries, you can [run the Yutani Python demo](https://gist.github.com/klange/af0903325077c7ff7a0814a9dc8d26e9); tip: Use the Python simple http server on your host and then `fetch` the script.

![screenshot of python](http://i.imgur.com/2LUS5Wh.png)
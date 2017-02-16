_This article is a work-in-progress._

# Building

## Prerequisites

ToaruOS's build system is not a professional, portable build system. You will need an environment very similar to the one I use myself in order to run the tools. I recommend the latest LTS release of Ubuntu as this is likely to be what I'm currently running. The scripts will attempt to get things working on some other Linux platforms. You should also be able to use Bash on Ubuntu on Windows (WSL).

## Get things set up

You will need `git` to check out the repository (some magic in the build tools may not function properly if you build from an archive - it is always recommended that you use a git checkout), and `make` to run most of the tools.

As ToaruOS currently depends on Python, and Python requires you to have a local installation of the same version to cross-compile that version, you will need to **install Python 3.6** on your host. You can build it from source, or install it from a package if available. At some point, we may make building a local Python 3.6 (if it is not already available) part of the toolchain build, but that is not the case as of this writing.

Additionally, the build tools assume your shell is bash. If you use Zsh or some other shell, please run a bash shell while building the OS.

## Build the Toolchain

1. To install the toolchain:

        make toolchain

    This will attempt to install several packages necessary for the toolchain and then provide instructions for continuing. You should follow those instructions if they differ from what is listed below. The toolchain build will take several minutes - possibly an hour, depending on your hardware. It will retrieve many archives of third-party software such as GCC, Binutils, and a handful of libraries used by the OS. It also builds gcc and binutils twice (for two different targets) and cross compiles all of the libraries, and this can take quite some time.

2. Activate the toolchain. Note that the space is significant - you are not running this script, you are sourcing it.

        . toolchain/activate.sh

3. Build the kernel and a first pass at the userspace.

        make

4. Install Python and pycairo.

        toolchain/install-python.sh
        toolchain/install-pycairo.sh

5. Rebuild the disk image.

        make clean-disk; make

## Trouble-shooting the toolchain

1. **"Your genext2fs does not support the -B (--block-size) argument."**

    You need a patched version of this tool, `genext2fs`. This patch ships by default in Debian, but has not reached other distributions. This software package is no longer maintained and the patch did not make it into a released version, so you will need to build the _current CVS HEAD_, not a release tarball.

2. **Python did not install and says that `python3.6` is missing. Can I skip installing Python?**

    You need to install a local build of Python 3.6 on your host. Python is required for the OS to function as several core applications were written in Python or ported from C versions. Python is a key part of the modern ToaruOS experience.

## Building CDs instead

Once you have a functioning toolchain, you can also build CDs. You need to clone the repository into a new directory, have your original toolchain activated, rebuild Python and Pycairo in the new checkout, and run `make cdrom`. GRUB and xorriso are required to build CDs.

# Running ToaruOS

From the development environment, you can run `make run` to launch a QEMU virtual machine. You can also run `make virtualbox` which will build a bootstrap CD and launch VirtualBox.

If you have built a CD, `make run` will run the CD instead of using a hard disk. For VirtualBox, use `make virtualbox-cdrom`.
Installation from scratch
=================

Mandexing has a few dependencies (including Qt5, Meson). Please install the following dependencies: `meson`, `qt5-devel`. For `dnf`, these will do:

```
meson
qt5-devel
```

For `apt-get`, these will do:

```
meson
qt3d5-dev
```

On Mac OS X, using `brew`:

```
$ brew install libpng meson qt5
```

Clone the Mandexing repository and enter the directory.

```
$ git clone https://www.github.com/helenginn/mandexing.git
$ cd mandexing
```

On Linux, configure meson and compile with ninja.

```
# Linux only
$ meson builddir
$ ninja -C builddir
```

On Mac (M-chip) with Xcode/clang, it is as follows:

```
# Mac OS X only
$ meson builddir
$ ninja -C builddir
```

On Windows, find a Linux machine.

Now you will have an executable in `{...}/mandexing/builddir/mandexing`, which you may run as so:

```
$ ./mandexing
```

Troubleshooting
============

If you are on a Mac M-chip and have ccp4-8.0 installed with automatic source, meson might pick up the wrong Qt libraries which are built for Intel instead. In this case please temporarily comment out the sourcing of ccp4 setup and try again.
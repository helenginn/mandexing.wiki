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

On Mac with Xcode/clang, extra compiler flags should be passed to get c++11 functionality required for Qt5.

```
# Mac OS X only
$ CXXFLAGS='-mmacosx-version-min=10.7 --std=c++0x -stdlib=libc++' meson builddir
$ ninja -C builddir
```

On Windows, find a Linux machine.

Now you will have an executable in `{...}/mandexing/builddir/mandexing`, which you may run as so:

```
$ ./mandexing
```
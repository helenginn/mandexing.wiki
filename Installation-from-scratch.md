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

Clone the Mandexing repository and enter the directory.

```
git clone https://www.github.com/helenginn/mandexing.git
cd mandexing
```

Configure meson and compile with ninja.

```
meson builddir
ninja -C builddir
```

Now you will have an executable in `{...}/mandexing/builddir/mandexing`, which you may run as so:

```
./mandexing
```
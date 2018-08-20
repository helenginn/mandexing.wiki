Installation from scratch
=================

Installation works using the meson build system. Please install meson (including the ninja dependency) first.

```dnf install meson```

Clone the Mandexing repository and enter the directory.

```
git clone https://www.github.com/helenginn/mandexing.git
cd mandexing
```

Configure meson and compile with ninja.

```
meson builddir
cd builddir
ninja
```

Now you will have an executable in `{...}/mandexing/builddir/mandexing`, which you may run as so:

```
./mandexing
```
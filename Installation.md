## Requirements
In order to build dzen you need the [Xlib header files](https://en.wikipedia.org/wiki/Xlib).

## Source
Edit `config.mk` to match your local setup (dzen is installed into the /usr/local namespace by default). By default dzen will not be compiled with Xinerama and XPM support. Uncomment the respective lines in config.mk to change this.

Afterwards enter the following command to build and install dzen (if
necessary as root):
```bash
make clean install
```

Optionally if you want to use dzen's gadgets:
```bash
cd gadgets
make clean install
```

## Packages
* [Arch Linux](http://www.archlinux.org/packages/community/i686/dzen2/) and the [Arch User Repository](https://aur.archlinux.org/packages.php?K=dzen2)
* [Debian](http://packages.debian.org/squeeze/dzen2)
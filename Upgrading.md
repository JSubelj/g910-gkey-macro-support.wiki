It is recomended to first uninstall the driver (as seen in [Uninstalling](https://github.com/JSubelj/g910-gkey-macro-support/wiki/Uninstalling) section), of course not removing the `/etc/g910-gkeys/config.json`.

## For not an ArchLinux based distro
After the uninstall run `sudo python setup.py install` and the program should install itself.
 

## For ArchLinux based distro
Even though the upper command will work on Arch based distros it is better to install the program by pulling the pkgbuild folder, building the .tar.gz with `makepkg` and installing with pacman: `pacman -U g910-gkeys-git-*.*.*-1-any.pkg.tar.xz` where you fill in the correct version number.

I will probably upload the PKGBUILD to AUR soon so you can update the driver with your favorite AUR helper.

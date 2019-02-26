# Logitech G910 keyboard gkey support for GNU/Linux (Project version: v0.2.2)

Because I didn't find any GKey support for Logitech G910 keyboard I decided to create this GKey mapper.
Code is based on an [issue](https://github.com/CReimer/g910-gkey-uinput/issues/3)
in [g910-gkey-uinput](https://github.com/CReimer/g910-gkey-uinput) project. I expanded the code, so that it is more 
user friendly to add functionality to GKeys.

The code is tested on Logitech G910 keyboard, OS: Manjaro, 4.19.1 Linux kernel, DE: kde plasma 5.14.3.

## Features
With this daemon you can effectively use your GKeys. You can bind shortcuts to it (ex. ctrl+c), you can typeout stuff and you can also run applications (to some extent; more on that here: [Why can't I run graphic programs by default](https://github.com/JSubelj/g910-gkey-macro-support/wiki/Why-can't-I-run-graphic-programs-by-default). And for all of that you don't even have to run a XServer, this can be all done from native cli.

## Installation
Note: From version 0.2.0 forward you don't need g810-led controller because disabling the mapping is done inside the driver.

The most basic installation (for non ArchLinux based distros) ~~(assuming you already have [g810-led controller](https://github.com/MatMoul/g810-led))~~ is as follows:
- clone the repo: `git clone https://github.com/JSubelj/g910-gkey-macro-support.git`
- run the installer: `chmod +x installer.sh; sudo ./installer.sh`
- ~~disable Gkeys to Fkeys mapping: `g910-led -gkm 1`~~
- start the daemon: `systemctl start g910-gkeys`
- and you are good to go! Press G1 button (with cursor on a writable area) and it should write out `Its WORKING!!!%%`
- if it does, then you are all set to configure the gkeys to your liking: [Configuration](https://github.com/JSubelj/g910-gkey-macro-support/wiki/Configuration)
- if it doesn't, don't despair and look into more detailed instructions [here](https://github.com/JSubelj/g910-gkey-macro-support/wiki/Detailed-installation)

### For Arch based distros:
- Copy the pkgbuild folder to your system and build the tarball: `makepkg`
- Install the tarball with pacman: `pacman -U g910-gkeys-git-*.*.*-1-any.pkg.tar.xz` (fill in the correct version number)

I will probably upload the PKGBUILD to AUR soon so you can install the driver with your favorite AUR helper.

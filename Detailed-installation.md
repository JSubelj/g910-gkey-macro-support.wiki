For Arch based distros: It's live on [AUR](https://aur.archlinux.org/packages/g910-gkeys-git/)

So, the most basic install isn't for you! Here you go:
 - First check that you have the needed requirements:
   - Python 3.7 (3.6 should work)
   - git
   - ~~[g810-led controller](https://github.com/MatMoul/g810-led) (we've got a package for Arch based distros: [aur](https://aur.archlinux.org/packages/g810-led-git/))~~
   - uinput kernel module (more on this [here](http://tjjr.fi/sw/python-uinput/#Usage))
   - If that's checked then onto the installation:
   - ~~disable Gkeys to Fkeys mapping: `g910-led -gkm 1` (probably will include that on program start)~~
     - ~~if you get: `Matching or compatible device not found !` and return code 2, after running this command, unplug and plug back the keyboard and run the command again (you should get no output and return code 0, that indicates it was executed successfully, or you can go to your browser and press G1. After running this command successfully it shouldn't open help.)~~
   - load uinput kernel module: `modprobe uinput` (on Manjaro should be loaded by default afaik) 
   - clone repo: `git clone https://github.com/JSubelj/g910-gkey-macro-support.git`
   - move to cloned repo: `cd g910-gkey-macro-support`
   - install it (you can do this the easy way with installer or your way):
      - with installer: `chmod +x installer.sh; sudo ./installer.sh`
      - by hand:
         - install with setuptools: `sudo python3 setup.py install --record files.txt`
         - now you can actually run `sudo g910-gkeys` and it should work but I do not recommend it, more on this here: [Why can't I run graphic programs by default](https://github.com/JSubelj/g910-gkey-macro-support/wiki/Why-can't-I-run-graphic-programs-by-default)
         - the installer will also run the following commands: `cp g910-gkeys.service /usr/lib/systemd/system; systemctl daemon-reload`
   - now that the driver is installed you can run it with: `systemctl start g910-gkeys` or (i'm discouraging it: `sudo g910-gkeys`
   - you can also enable it (so that it will run on startup) with: `systemctl enable g910-gkeys`
   - and that't it. The driver should work and pressing the G1 key should typeout `Its WORKING!!!%%`

Now that you installed it you can configure your Gkeys mapping as described here: [Configuration](https://github.com/JSubelj/g910-gkey-macro-support/wiki/Configuration)

If the driver still doesn't work correctly troubleshoot it as described here: [Troubleshooting](https://github.com/JSubelj/g910-gkey-macro-support/wiki/Troubleshooting)



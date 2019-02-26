So to uninstall this driver you need files.txt created on installation or [install](https://github.com/JSubelj/g910-gkey-macro-support/wiki/Detailed-installation) the program again so that the files.txt is created.

 - Now you can run: `cat files.txt | sudo xargs rm -rf`
 - To remove the module from pip you should run `pip list | grep g910` and then `sudo pip uninstall ${names that were returned by the previous command}`. This is because I renamed the driver from "g910-gkey-macro-support" to "g910-gkeys" for shorter and easier understanding.
 - This will delete all installed files from your system. Now I also recommend disabling the service (if you enabled it) so that you don't have any unneeded errors in you journal: `systemctl disable g910-gkeys`
 - You can also remove the service file with: `rm /usr/lib/systemd/system/g910-gkeys.service`
 - If you won't be reinstalling the program (sad to see you go), you should also remove the configuration, so it doesnt bloat your `/etc/` folder: `rm /etc/g910-gkeys -rf`
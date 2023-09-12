There are two ways to run a graphical program like the gnome-terminal with the press of a gkey. You can configure a Shortcut or just use the run command.

## Shortcut
If you want to launch graphical programs by pressing g-keys just set a shortcut to run a program in your shortcut manager, assign that shortcut to a GKey and you're good to go! If your not sure how to do it you can take a look at the [advanced How-To](Configuration-strict-user-environment.org).

## Run command
You can config a run command to start a graphical program with `nohub <program>`. The use of `nohub` will keep the program open. If the program writes to stdout you need to redirect it to /dev/null. Here is an example how to open the gnome-terminal:
```
nohup gnome-terminal & 2>&1 > /dev/null
```
You can also specify which display the program will show up on by setting up the DISPLAY variable like so:
```
DISPLAY=:0 nohup gnome-terminal & 2>&1 > /dev/null
```

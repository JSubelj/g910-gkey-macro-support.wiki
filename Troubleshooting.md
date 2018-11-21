So you stumbled on a trouble and you don't look where to look at what went wrong. No problem, I'm here to help.

The main information you can get is systemd logs and drivers log. Systemd status and logs can be found by running:

- status: `systemctl status g910-gkeys`
- logs: `journalctl -u g910-gkeys`

Those two should give you enough information to figure out why the driver didn't start or shut down unexpectedly.

If the driver runs but does not work as you expect it to, then your best place to look is in: `/var/log/g910-gkeys.log`, where the behaviour of the driver is logged. There you can see if there is a problem with your [configuration](https://github.com/JSubelj/g910-gkey-macro-support/wiki/Configuration) or if there are errors (like not finding the device). 

If you still can't figure out why it doesn't work, check that you disabled Fkeys to Gkeys mapping with `g910-led -gkm 1`. If still nothing, I recommend restarting the driver with `systemctl restart g910-gkeys`. If still nothing then try restarting your computer or plugging the keyboard in and out. 

If nothing helps, try reinstalling the software and then if still nothing, open an [issue](https://github.com/JSubelj/g910-gkey-macro-support/issues) and describe your problems and I'll try to help you.
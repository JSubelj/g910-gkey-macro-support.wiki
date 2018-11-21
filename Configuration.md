Because I'm from [Slovenia](https://en.wikipedia.org/wiki/Slovenia) the default keymapping is set to slovene (if you pressure me enough I'll change it, ok). So probably the write out of the default configuration for G1 key was not `Its WORKING!!!%%`. So to the config with you! 

## Location
Config is located in: `/etc/g910-gkeys/config.json` and is written in json format.

## Config layout
The driver is set up so that it will work without any data in config (using the default data written in [supported_configs.py](https://github.com/JSubelj/g910-gkey-macro-support/blob/master/lib/data_mappers/supported_configs.py)) so the data written in `config.json` can be `{}` and it will work, but that doesn't really add any functionality at all. So the default config (which the driver writes on first run) is:
```
{
    "__comment": "following hotkey types are supported: nothing, typeout, shortcut and run; only en and si keyboard mappings are currently supported",
    "keyboard_mapping": "si",
    "g1": {
        "hotkey_type": "typeout",
        "do": "Its WORKING!!!%%"
    },
    "g2": {
        "hotkey_type": "nothing",
        "do": ""
    },
    "g3": {
        "hotkey_type": "nothing",
        "do": ""
    },
    "g4": {
        "hotkey_type": "nothing",
        "do": ""
    },
    "g5": {
        "hotkey_type": "nothing",
        "do": ""
    },
    "g6": {
        "hotkey_type": "nothing",
        "do": ""
    },
    "g7": {
        "hotkey_type": "nothing",
        "do": ""
    },
    "g8": {
        "hotkey_type": "nothing",
        "do": ""
    },
    "g9": {
        "hotkey_type": "nothing",
        "do": ""
    }
}      
```
With `keyboard_mapping` key you can set your keyboard layout.  Also not all possible characters are supported (yeah no emojis!). Supported characters and control keys can be viewed in [supported_keys.txt](https://github.com/JSubelj/g910-gkey-macro-support/blob/master/docs/supported_keys.txt) (or if you like to dwell in python dicts: [char_uinput_mapper.py](https://github.com/JSubelj/g910-gkey-macro-support/blob/master/lib/data_mappers/char_uinput_mapper.py))

## Config keys
There are two main types of config keys. One is `keyboard_mapping` with which you can set your keyboard layout. Currently only `si` and `en` layouts are supported, that can be also viewed in [supported_configs.py](https://github.com/JSubelj/g910-gkey-macro-support/blob/master/lib/data_mappers/supported_configs.py). The second ones are the `g*` keys. They add functionality to gkeys.

In each `g*` object you have two entities `hotkey_type` and `do` which set what to do when a gkey is pressed.

### Hotkey types
There are currently 4 hotkey types: `nothing`, `shortcut`, `typeout` and `run`, their functionality is as follows:
- `nothing`:  Do nothing
- `typeout`: Types out what is written in "do" key, as you would on a keyboard (note: new line is `\n` and tab is `\t`)
- `shortcut`: Clicks keys that are separated by a comma at the same time (ex. for copying "ctrl+c", or pasting and writing out: "ctrl+v,i, ,d,i,d, ,i,t"). For characters only simple ones (without altgr or shift pressing) are supported so characters like @ can't be typed in shortcut, you'll have to use typeout for that.
- `run`: Runs a command from command line (in daemon mode only CLI programs more about this here: [Why can't I run graphic programs by default]())

Also not all possible characters and control keys are supported (yeah no emojis!). Supported characters and control keys can be viewed in [supported_keys.txt](https://github.com/JSubelj/g910-gkey-macro-support/blob/master/docs/supported_keys.txt) (or if you like to dwell in python dicts: [char_uinput_mapper.py](https://github.com/JSubelj/g910-gkey-macro-support/blob/master/lib/data_mappers/char_uinput_mapper.py)).


It is also worth pointing out that Enter and Tab keys are pressed while typing out `\n` and `\t`, so you can use this when controlling a program like vim or terminal without using `shortcut`.

## Example config for writing a test file by pressing gkeys
```
{
    "keyboard_mapping": "si",
    "g1": {
        "hotkey_type": "shortcut",
        "do": "ctrl+alt+t"
    },
    "g2": {
        "hotkey_type": "typeout",
        "do": "vim /tmp/test-gkey.txt\n"
    },
    "g3": {
        "hotkey_type": "typeout",
        "do": "iThis Is a Test \n \t also %$&$\"& characters."
    },
    "g4": {
        "hotkey_type": "shortcut",
        "do": "esc"
    },
    "g5": {
        "hotkey_type": "typeout",
        "do": ":wq\n"
    },
    "g6": {
        "hotkey_type": "typeout",
        "do": "cat /tmp/test-gkey.txt\n"
    }
}   
```

## Debugging and what not
So if you have written your config and the daemon doesn't run then you most likely have an error in config file. Run it through a [json parser](https://duckduckgo.com/?q=json+parser&t=ffab&ia=answer) and correct it. Then if the functionality still isn't what you expect, look into the logs (at /var/log/g910-gkey.log) there should be a warning of what is wrong, similar to this:
`2018-11-21 19:21:40,576 [WARNING] {lib.data_mappers.config_reader} - Error(s) in config: {'g3': {'hotkey_type': 'typout does not exist!'}, 'g6': {'hotkey_type': 'typout does not exist!'}}`, which says that `typout` does not exist for `hotkey_type`. To correct it I had to change `'hotkey_type': 'typout'` to `'hotkey_type': 'typeout`.

### Possible enhancements
In the future I will probably implement [g810-led](https://github.com/MatMoul/g810-led) so that gkey change to other then default color when they are assigned to something else then `nothing`.
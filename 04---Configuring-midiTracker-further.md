I designed midiTracker to be documented as good as I can do it, to give it longevity and also to give power to you, the user!

## Changing the Keymap

In the first lines of the main python file you can find the applications keymap. Change the values on the right hand side of the ```:``` to your new key. MidiTracker does not scan for competing keys, so be carful. When changing to a right handed navigation like ```w a s d``` for left up down right, the default modifiers and panic buttons will need to be reassigned, too.

Alphabetic characters are case sensitive so you can use shift as a kind of own modifier. To get the right values for special keys, check the "curses_echo_keys.py" (tbd: #40) in the cloned folder.

```

# INPUT
KEYMAP = {
    "up" :      "KEY_UP",
    "down":     "KEY_DOWN",
    "left":     "KEY_LEFT",
    "right":    "KEY_RIGHT",
    "moda":     "a",
    "modb":     "s",
    "delete":   "x",
    "quit":     "Q",
    "save":     "S",
    "panic":    "w",
    "restart":  " ",
    "help":     "h",
    "song":     "1",
    "chain":    "2",
    "phrase":   "3",
    "config":   "4",
    "visualizer":"5",
    "help":     "h",
    "copy":     "c",
    "paste":    "v",
    "flood":    "V"
    }

```

MidiTracker is controlled by your keyboard. This document shows the keymap which midiTracker has preconfigured, you can change the assignment of keys in the top of the main miditracker.py file.

### Change Screens

```1``` : Song Screen

```2``` : Chain Screen

```3``` : Phrase Screen

```4``` : Config Screen

```5``` : Visualizer Screen (Press any key to leave)



### Move the cursor:

```Arrow Keys ← → ↑ ↓``` : Navigation on Data Grid

### Edit notes:

```a``` : Modifier 1 (Screen highlights in green)

&emsp; ```Mod1 + ←``` : -12 units / 1 Octave

&emsp; ```Mod1 + →``` : +12 units / 1 Octave

&emsp; ```Mod1 + ↓``` : -1 unit / Semitone

&emsp; ```Mod1 + ↑``` : +1 / Semitone

&emsp; ```c``` : copy value

&emsp; ```v``` : paste value

&emsp; ```shift + v``` : flood value, writes copy buffer to all steps

### Change Chains and Phrases:

```s``` : Modifier 2 (Screen highlights in yellow/orange)

&emsp; ```Mod2 + ↓``` : View next Phrase or Chain

&emsp; ```Mod2 + ↑``` : View last Phrase or Chain

&emsp; *The arrows for switching between chains and phrases are fipped as it made more sense for me. Makes it feel like there is a wheel you scroll through to get to the element you're looking for.* 

### Other controls:

```w``` : Panic (stops all Midi Messages)

```Space``` : Stop / Restart Song

```Shift + s``` : Save

```Shift + q``` : Quit


## Saving / Loading

Miditracker automatically saves your file when you quit a session with ```shift ü q``` button. This save is available in ```savestate.json``` and will always be overwritten you quit a session.

You can save the current state of your file with the ```shift + s``` combination. Files will have this format ```230509-21-55.json```and will be saved next to your midipython.py file. If you want to load a state use:

```miditracker.py -load yoursavefile.json```

## PANIC / STOP ALL NOTES / RESTART
Use the ```space``` key to stop all playing midi channels and notes. This also restarts playback.

## Quitting
process can be closed with ```shift + q``` .

## More Screenshots

![A screenshot of miditracker in action, showing the phrase editor](/Documentation/screen_2.png)

![Chain editor](/Documentation/screen_3.png)

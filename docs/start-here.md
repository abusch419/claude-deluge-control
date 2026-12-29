# Start here

## 1. Install the tools
```bash
python3 -m venv .venv
```
```bash
.venv/bin/pip install -r requirements.txt
```

## 2. Firmware
Most commands need the custom firmware: buttons, pads, knobs, notes, loading and saving songs. It's in the download as `firmware/deluge-v1.3.0-r15.bin`. Without it, you can still read the screen, copy files to and from the card, and use `follow.py` and `listen.py` on official community firmware 1.3.0, which is also in the download.

Same as the r15 build that has been running on a Deluge, with one folder name in a debug text blanked. This exact file hasn't been installed on a Deluge yet. Keep the official 1.3.0 file on your computer so you can go back.

To install either one:
1. Back up the whole SD card to your computer.
2. Copy the one `.bin` you want to the top folder of the card. Remove any other `.bin` there.
3. Hold SHIFT while turning the Deluge on. The screen stays blank while it installs. Don't touch the power.
4. Delete the `.bin` from the card afterwards.

To go back from the custom build, install `firmware/deluge-c1_3_0-official.bin`. Never update the bootloader: that is the one step that can break it for good. See [never-brick.md](never-brick.md).

## 3. Settings on the Deluge
Open the settings menu with SHIFT + SELECT.
- Custom firmware only: turn on USB Remote Control. It is off by default.
- To see drum triggers on the computer: MIDI > Devices > DIN ports > MIDI-Thru > On. Installing firmware resets this.
- To use `follow.py`: MIDI > MIDI Follow > Channel A = 1.

## 4. First test
With the custom firmware:
```bash
.venv/bin/python deluge.py state
```
It should print the name of the open song. Then open this folder in Claude Code and ask it to list the clips in the song.

## Good habits
- Stop the song before loading another one. Loading while it plays can freeze the Deluge.
- Keep echo feedback low. High settings can keep getting louder after you stop.
- Save under a new name before big changes.

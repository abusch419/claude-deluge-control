# claude-deluge-control

Lets Claude Code (or you, from a terminal) work a Synthstrom Deluge over USB: press its buttons, turn its knobs, read its screen, and read or write the notes in a song.

The music stays on the Deluge. Nothing here streams notes to it. It works the Deluge the way a person does, so a song plays the same with the computer unplugged.

## What it can do

| Command | What it does |
|---|---|
| `deluge.py state` | Shows the open song, the current view, tempo, and whether it's playing |
| `deluge.py press PLAY`, `pad 3 4`, `knob TEMPO 2` | Presses a button or pad, or turns a knob |
| `deluge.py screen`, `pads` | Reads the screen and the pad colours |
| `deluge.py load SONGS/NAME.XML` | Opens a song |
| `live.py song`, `notes 1` | Lists the clips, or the notes in one clip |
| `live.py write 1 60 0:96:100` | Writes a note into a clip: position, length, velocity |
| `live.py save SONGS/NAME.XML` | Saves the song |
| `tools/upload.py`, `tools/download.py` | Copies a file to or from the card over USB |
| `tools/backup.py` | Copies your songs, kits and synths to `card-backup/` |
| `tools/safe_check.py SONG.XML` | Warns about echo settings that can run away and get loud |
| `follow.py lpfFrequency 80` | Turns a knob on the selected track by name |
| `listen.py` | Prints incoming MIDI, such as drum trigger hits |
| `snare_throw.py` | Optional: snare hits throw echo on an Allen & Heath QU-16 mixer |

## What you need

- A Mac and a Synthstrom Deluge with an OLED screen, connected by USB
- Python 3.11 or newer
- For most commands, custom firmware. See below
- Claude Code, if you want Claude to do the driving

## The custom firmware

It's in the [download](https://github.com/abusch419/claude-deluge-control/releases/tag/v1.0) as `firmware/deluge-v1.3.0-r15.bin`. The source is the public [`claude/newclip` branch](https://github.com/abusch419/DelugeFirmware/tree/claude/newclip) of the community firmware, at commit `8db70422`.

Same as the r15 build that has been running on a Deluge, with one folder name in a debug text blanked. This exact file hasn't been installed on a Deluge yet. Keep the official 1.3.0 file on your computer so you can go back.

Known problem in r15: sampling into a kit row can lock the Deluge up. The newest source fixes it.

- **Needs it:** everything in `deluge.py` and `live.py` except `deluge.py screen`: buttons, pads, knobs, reading the song, notes, loading and saving.
- **Works on official community firmware 1.3.0:** `deluge.py screen`, the three file tools in `tools/` that use the card, `follow.py` and `listen.py`. `safe_check.py` and `snare_throw.py` don't talk to the Deluge.

## Start

1. Back up your SD card.
2. Follow [docs/start-here.md](docs/start-here.md). It covers the firmware, the settings and a first test.
3. Read [docs/never-brick.md](docs/never-brick.md) before installing any firmware. Never update the bootloader.

## Good to know

- This is not [deluge-claude-control](https://github.com/abusch419/deluge-claude-control), which lights up the Deluge's pads to show what Claude Code is doing. This one works the Deluge itself.
- There is no license for these tools yet. The firmware files in the download keep their own license, included beside it.

This is a hobby project with no warranty. Firmware and card writes are at your own risk.

# Driving an Allen & Heath QU-16 from the Mac

Ports: send on `QU-16 MIDI In`, listen on `QU-16 MIDI Out` (USB). MIDI channel 1 (B0/90).
Official document: https://www.allen-heath.com/content/uploads/2023/06/Qu_MIDI_Protocol_V1.9.pdf

CH numbers: FX send master 1-2 = 00-01, FX return 1-4 = 08-0B, input 1-16 = 20-2F, Main LR = 67.

- Fader: `B0 63 CH, B0 62 17, B0 06 VA, B0 26 07`, VA 00 = -inf, 62 = 0 dB, 7F = +10 dB.
- Input send to FX1/FX2: `B0 63 CH, B0 62 20, B0 06 VA, B0 26 10|11`.
- Mute on: `90 CH 7F, 90 CH 00`. Mute off: `90 CH 3F, 90 CH 00`.
- Delay FX time is settable (ID 48/49, taps VX 05/07); feedback and other FX params are NOT controllable over MIDI.
- NEVER send `B0 63 00, B0 62 5F` (Remote Shutdown: needs a hard power reset).

The mixer does not report state when asked; it only reports controls a person moves. So set what you need (levels, mutes) explicitly at start instead of assuming.

`snare_throw.py` expects: snare on input 2, kit on inputs 1-4, Deluge on inputs 7-8, and a delay on FX2. Change the channel numbers at the top of the script if yours differ.

## Send setup (from the manual, applied by snare_throw.py on start)
- Mix Assign: `63 CH, 62 55, 06 01, 26 11` turns an input's FX2 send on.
- Pre/Post: `63 CH, 62 50, 06 01|00, 26 11` = pre|post fader for FX2. Kit inputs are set PRE so the echo works even with drum faders down.
- LR Assign: `63 CH, 62 18, 06 01, 26 07` (used on FX2 return, CH 09).
- PAFL select: `63 CH, 62 51, 06 00|01, 26 07` (so the Mac can turn PAFL off).

- Scene recall: `B0 00 00, B0 20 00, C0 SS` (SS = scene - 1). Scenes can be recalled over MIDI, not stored.

Issue is that the volume is mapped to PCM rather than master.

it doesn't work with cli overrides or by creating executable script files and mapping them to the keys, it must be set via the gui keymapper itself.

Volume up:
amixer -c1 sset PCM 5%+ unmute

Volume down:
amixer -c1 sset PCM 5%-

The range will be 14%-100% in the volume visualizer but 14% represents zero, but now your volume keys will raise and lower the volume with full quality.

Tested on Bazzite and Nobara (both are fedora variants).

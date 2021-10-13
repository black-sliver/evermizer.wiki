# Scripts

SoE uses scripts with custom instructions (byte code) for things like opening chests, dialog, etc.

Active scripts are stored in `$7e28fc` onward with 0x4f bytes per script.
* Bytes `+0..+2` are script's current instruction address (as 24bit bus address).
* Byte `+3` defines if the script (slot) status (e.g. filled/active).

Scripts are being added to the list through code at `$8ccf18` (`JSL` there).
* Address (`+0..+2`) is set from `$26..$28 + #$920000` excluding lower half banks by shifting `#$8000` bit [1].
* Status (`+3`) is set to 2.
* Script arguments (and caller?) are copied from `$7e0e80..93` to `+0x0f..0x22`.


[1] basically 000bbbbb baaaaaaa aaaaaaaa becomes #$920000 + 00bbbbbb 1aaaaaaa aaaaaaaa\
This is due to how continuous bus addressing in hirom works.\
For example `$000000` becomes `$928000`, `$008000` becomes `$938000`.
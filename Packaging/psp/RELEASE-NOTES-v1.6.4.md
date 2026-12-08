# DevilutionX PSP v1.6.4

This version removes the need to change ARK-5's memory setting. Previously, ARK-5 users had to set Extra RAM to Force Max, or the game crashed on the loading screen after picking a character. DevilutionX now asks ARK-5 for the PSP's extra RAM itself, so it works with **Use Extra Memory** on **Default** or **Auto**. Tested on a PSP-3000 with ARK-5 set to Default.

The EBOOT now sets `MEMSIZE=1` instead of `MEMSIZE=2`. ARK-5 gives `MEMSIZE=2` homebrew only an extra 16 MB (40 MB in total), which is not enough for DevilutionX, while `MEMSIZE=1` gets the maximum (55 MB), the same as Force Max. ARK-4 already gave the maximum for either value, so nothing changes there. If Use Extra Memory is set to **Off**, ARK-5 ignores this request and the game still runs out of memory.

Everything else is the same as v1.6.3, including sleep mode support. This is a **new EBOOT**, built from this fork's `upstream-psp` branch.

Extract `devilutionx-psp-v1.6.4.zip` into `PSP/GAME/DevilutionX/`. The ZIP contains `EBOOT.PBP`, `assets/`, `mods/hf/`, and `README-PSP.txt`. **No Diablo, Hellfire, or shareware MPQs are included.** Supply your own game data as described in the included README. When upgrading, you can replace the existing files and keep your MPQs and save files.

The original WAV-audio `spawn.mpq` extracted from Blizzard's `diablosw.exe` is the tested shareware archive for PSP-3000. The smaller MP3-audio `spawn.mpq` from the [DevilutionX assets download](https://github.com/diasurgical/devilutionx-assets/releases/latest/download/spawn.mpq) remains a known PSP compatibility issue and can power off the device. This does not mean the official archive is damaged or unsuitable for other platforms.

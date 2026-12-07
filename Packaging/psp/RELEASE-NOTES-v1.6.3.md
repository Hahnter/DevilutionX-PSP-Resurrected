# DevilutionX PSP v1.6.3

This version adds **sleep mode support**. Briefly flick the PSP's power switch to put it to sleep, and flick it again to pick up where you left off. Previously, waking the PSP closed DevilutionX.

Waking from sleep failed because the PSP invalidates open Memory Stick files while it sleeps, and the game keeps its MPQ data files open. DevilutionX now pauses reading game data while the PSP goes to sleep, then reopens its data files when it wakes. If the PSP is put to sleep while the game is saving, it waits until the save has finished. Tested on a PSP-3000.

This is a **new EBOOT**, built from this fork's `upstream-psp` branch. It is otherwise the same as v1.6.2, which used the reviewed PSP code from [diasurgical/DevilutionX PR #8724](https://github.com/diasurgical/DevilutionX/pull/8724).

Extract `devilutionx-psp-v1.6.3.zip` into `PSP/GAME/DevilutionX/`. The ZIP contains `EBOOT.PBP`, `assets/`, `mods/hf/`, and `README-PSP.txt`. **No Diablo, Hellfire, or shareware MPQs are included.** Supply your own game data as described in the included README. When upgrading, you can replace the existing files and keep your MPQs and save files.

ARK-5 users: set Extra RAM (high memory) to Force Max before playing, as described in the README.

The original WAV-audio `spawn.mpq` extracted from Blizzard's `diablosw.exe` is the tested shareware archive for PSP-3000. The smaller MP3-audio `spawn.mpq` from the [DevilutionX assets download](https://github.com/diasurgical/devilutionx-assets/releases/latest/download/spawn.mpq) remains a known PSP compatibility issue and can power off the device. This does not mean the official archive is damaged or unsuitable for other platforms.

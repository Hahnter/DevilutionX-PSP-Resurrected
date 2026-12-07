DevilutionX PSP v1.6.3
=====================

Extract this ZIP into ms0:/PSP/GAME/DevilutionX/ on your PSP Memory Stick
(or the equivalent PPSSPP game folder). The layout must be:

  PSP/GAME/DevilutionX/EBOOT.PBP
  PSP/GAME/DevilutionX/assets/
  PSP/GAME/DevilutionX/mods/hf/

Keep the subdirectories inside assets/ and mods/hf/. No renaming is needed.
Use the assets/ directory supplied with this EBOOT. A separate
devilutionx.mpq is not needed.

Supply your own game data in the same folder as EBOOT.PBP:

  Diablo:    DIABDAT.MPQ
  Hellfire:  DIABDAT.MPQ, hellfire.mpq, hfmonk.mpq, hfmusic.mpq, hfvoice.mpq
  Shareware: spawn.mpq extracted from Blizzard's original diablosw.exe

Original Blizzard installer source: http://ftp.blizzard.com/pub/demos/diablosw.exe

For Hellfire, enable the single Hellfire entry under Mods in the game.
For a shareware-only install, leave out DIABDAT.MPQ and the Hellfire MPQs.
The known-good original spawn.mpq tested on a PSP-3000 is 50,274,091 bytes
and has SHA-256:
ea7de65bd1f12f1d04561c62a68f80eb36341e224974e1d93931fe82dc814e75
The 25,448,219-byte spawn.mpq from the DevilutionX assets download at
https://github.com/diasurgical/devilutionx-assets/releases/latest/download/spawn.mpq
has SHA-256 64427cd7c1ba904eaa2e0031c16a6b136d0ecef9abc888c5ff8344b459356e38.
It contains MP3 audio and does not currently work with this PSP build on a
PSP-3000. In a controlled PSP test, the same game data and MPQ layout worked
with WAV audio but powered off the PSP when the audio was changed to MP3.
This points to a PSP-port MP3 audio compatibility issue. There is no evidence
that the official DevilutionX download is damaged or unusable elsewhere.

ARK-5 users: set Extra RAM (high memory) to Force Max in the ARK-5
settings before playing. With extra RAM off, the game runs out of memory
and crashes on the loading screen after you pick a character. Force 16
may also be enough. Leave it off for retail games that use cheat plugins.

No Diablo, Hellfire, or shareware MPQ data is included in this download.

Graphics offers 640x480 (4:3) and 848x480 (Widescreen) logical resolutions.
The widescreen mode shows a wider view without stretching a 4:3 frame.

Sleep mode is supported: briefly flick the power switch to put the PSP to
sleep, and flick it again to continue where you left off. If you sleep
while the game is saving, the PSP waits until the save has finished.

This release adds sleep mode support to the reviewed PSP code from
diasurgical PR #8724 (as of commit 3cbb7a6ee) on the fork's upstream-psp
branch.
The older v1.5.1 release was built from the separate psp-enhanced branch.

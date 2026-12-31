# Yo-kai Watch 3 HD - English & Cheats Addon

Unofficial add-on for WibWobYT's Yo-kai Watch 3 HD. No game files are included: you need your own ROM.

NOTE TO WibWobYT: If you want to use this for the project then just use it, no need to ask. You were probably going to do something like this anyways. If you want me to take it down, all you need to do is ask.

SET UP (drag and drop)
1. Download and extract the original Yo-kai Watch 3 HD. (https://github.com/WibWobYT/yw3-hd/releases/download/LAUNCH/YW3-HD-Launcher.zip
)
2. Open this zip and drag everything inside it into that folder, next to Launcher.exe.
   Already using the European version? Drop the files into the folder you already have.
3. Close the game and the launcher if open, then double-click Add-USA.bat.
   This turns the folder into the USA version. The European files go in the "backup" folder.
4. Open Launcher.exe. Choose your own USA ROM (base game, decrypted .3ds, .cci or .cia),
   click "Prepare the game", then "Play".
   Preparing needs an internet connection and takes a while, but only the first time.
   If you already prepared the European version, its HD pictures and movies are reused.

SWITCHING
To go back to Europe: open the "backup" folder and double-click restore.bat.
To go to USA again: double-click Add-USA.bat.
Each version keeps its own saves, settings, cheats and prepared game, so you don't have to prepare it again.
Don't delete the "backup" folder: it holds the version you aren't using, with its saves.

CHEATS
1. Open the game's launcher, click Settings, then the Cheats tab.
2. Tick the cheats you want, click OK, then start the game.

"Remove outlines" for the USA version is included, turned off.
To add more, click "Edit cheats..." in that tab, paste them at the bottom of the file and save it.
Codes must be made for your exact version of the game (USA or Europe, and the base game, not update 1.3).

Only want cheats on the European version? Double-click Add-USA.bat, then backup\restore.bat. The tab stays.
The tab comes from a small file the setup adds, jeu\mf.dll. To remove the tab, delete that file.
Its source code is usa_files\cheats_tab.c.

ROMFS MODS
The game already supports them (i think). Put the mod's files here, laid out as in the game:
  Europe:  jeu\data\mods\00040000001D6800\romfs   (while the folder is the European version)
  USA:     jeu\data\mods\00040000001D6700\romfs   (while the folder is the USA version)

UPDATES
Only the European version updates itself. To update USA:
1. Double-click backup\restore.bat to go back to Europe.
2. Open the game with internet and let it update, then close it.
3. Double-click Add-USA.bat.
Your saves, settings and cheats are kept. If it says a newer USA pack is needed, the update changed too much
for this one, and nothing is changed.
If the USA game stops working after an update, delete jeu\jeu.dll and jeu\data\fait_code while the folder is the
USA version, then open Launcher.exe and click "Prepare the game" again.

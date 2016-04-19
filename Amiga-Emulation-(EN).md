Amiga emulation is based on UAE4ARM pi port, You can not launch emulator into GUI by now, but you can launch games from kodi's Advanced Launcher. Games must be ".adf" files. All files from Multi-disk games must be named the same adding "_Disk1.adf", "_Disk2.adf"... like this:
> name of the game_Disk1.adf

> name of the game_Disk2.adf

> name of the game_Disk3.adf

> ...

You will need a mouse in order to start games and a keyboard to exit, save/load states...

Also you can exit using ssh:
```
pkill uae4arm
```
> There is a work in progress libretro core port of this emulator. When it will be released I will use it instead.
"Made with the Witcher III Modding Tool, developed and released by CD PROJEKT RED for use with The Witcher III: Wild Hunt. © 2014 and © CD PROJEKT RED. All rights reserved. Check out the Witcher III Modding Tool here: [http://redkit.cdprojektred.com/]"

Native Quest Hook
Quest block events for The Witcher 3 Remastered, in WitcherScript.
https://www.nexusmods.com/witcher3/mods/15527

This folder holds the scripts other mods use. NativeQuestHook.asi goes in bin\x64_dx12 and needs
Ultimate ASI Loader there too: https://www.nexusmods.com/witcher3/mods/13671 (it adds winmm.dll). Without the .asi, mods using this still run and simply hear nothing.

Updating from 1.1.0 or older? Delete mods\modNativeQuestHook first: this folder replaces it, and the game cannot load both.
Keep this folder's name. It sorts last so that the game loads it after the mods that use it.

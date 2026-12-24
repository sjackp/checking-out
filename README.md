<div align="center">

# Checking Out – Chapter 2 Safehouse Restored

The Starlet Motel gets boarded up after Chapter 2 and you lose room 06 as a safehouse. This mod restores the motel and gives you the safehouse back in later chapters.

[**Download**](https://github.com/sjackp/checking-out/releases/latest) · [Install](#install) · [Changelog](CHANGELOG.md) · [Report a problem](#report-a-problem) · [Discord](https://discord.gg/uFNfZY4MCX) · [Fluxer](https://fluxer.gg/YsZkVK3l)

</div>

<!-- photos -->
![The Starlet Motel in the morning](images/cover.jpg)
<!-- /photos -->

> [!WARNING]
> **Don’t just delete this mod.** Turn it off in the game, save, close the game, then delete it. If you skip this, the safehouse icon may stay on your map. [How to remove it](#remove-it)

## What this mod does
- **Gives you room 06 back as a safehouse,** with the safehouse icon on your map. Jason and Lucia can both use the bed and wardrobe.
- **Restores the motel grounds.** It removes the boards and police tape and brings the pool back.
- **Turns the lights back on.** The outside lights run from 18:00 to 06:00 and the sign is always lit.
- **Opens the reception and cleans it up.** The ATM inside may not work.
- **Works by itself.** The motel comes back shortly after your save loads.

## What you need

GTA VI Xbox 1.0.2.1 (build `1794606036`) on Windows, and a launcher that loads native `.dll` mods. You also need a save where the Starlet Motel is boarded up.

You don’t need ViceHook or VISE.

## Install

1. Make a copy of your save.
2. In Vodka, turn on **Native mods**, then click **Open folder** next to **Mods folder**.
3. Close the game if it’s running.
4. Unzip the download and copy `Starlet.dll` into that folder.
5. Start the game and load your save.

<!-- photos -->
![The Starlet Motel pool and rooms by day and night](images/grid-starlet.jpg)
<!-- /photos -->

## Rent the other rooms

Add [Leonida Motels](https://github.com/sjackp/leonida-motels) to rent the other Starlet rooms, along with rooms at three more motels. Room 06 stays your safehouse.

## Keys

You don’t need these for normal play.

| Keys | What they do |
| --- | --- |
| **Ctrl+Shift+F12** | Turns the mod off until you load a save again. Also turns off Home Sweet Home if you have it |
| **Ctrl+Shift+F7** | Turns the mod on or off |

## If something is wrong

- **The motel is still boarded up.** Look for `Starlet.log` in your mods folder. No log means the launcher didn’t load the mod, so check that **Native mods** is on.
- **The reception still looks wrecked.** It gets cleaned up while you’re outside, so step out for a moment.
- **The safehouse icon is still there after removing the mod.** Go back to the copy of your save.

## Remove it

**Don’t just delete the mod.** Turn it off in the game first, or the safehouse icon may stay on your map.

1. Load your save and press **Ctrl+Shift+F12**. The motel goes back to boarded up. Check that the icon is gone from your map.
2. Save the game. Don’t load another save first, or the mod may turn back on.
3. Close the game.
4. Delete `Starlet.dll` and `Starlet.log` from your mods folder.

Next time you play, load the save you just made. Older saves made with the mod on may still show the icon.

The shortcut also turns off Home Sweet Home if you have it. If you’re keeping that mod, it comes back the next time you start the game. You don’t need these steps to update the mod.

## Tested on

I tested it on Vodka 0.9.0, larp-more-better 0.8.1 and LarpCity v1.4-rc.2. Other launchers haven’t been tested. If you try one, tell us how it goes.

## Report a problem

Post in **#feedback** on [Discord](https://discord.gg/uFNfZY4MCX) or [Fluxer](https://fluxer.gg/YsZkVK3l). Say who you were playing and what happened, and attach `Starlet.log` from your mods folder. Copy it before you start the game again, because each launch starts a new log.

## Source code

The source isn't public. If you're a modder and want to use something from this mod, ask me on Discord (https://discord.gg/uFNfZY4MCX). I'm usually happy to help if you credit and link the mod.

## Credits

Includes adapted [ViceHook](https://github.com/0x000NULL/vicehook) code by Ethan Aldrich, [MinHook](https://github.com/TsudaKageyu/minhook) by Tsuda Kageyu, and native declarations based on the GTA VI NativeDB. Their licenses are in the `licenses` folder. This is an independent mod with no affiliation with the makers of GTA VI.

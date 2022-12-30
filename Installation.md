## Disclaimer
LemonLoader developers are not responsible for broken games, lost save data, account bans, etc. Use at your own risk.

## Video Installation Tutorials
- [ADB Bridge (2012 Edition)](https://youtu.be/uYvJ6V1qMMA)
- [ADB Bridge (no voice/text instructions)](https://youtu.be/UQsKnoXFaeA)
- Note: I plan on making proper tutorials with voice instructions, but I am both lazy and not a fan of speaking so...

## Text Installation Tutorial

There are currently 2 methods of installation, both are mostly the same, though one is better suited for large games or ones with data you need to save.

- [Installation (Standard)](#standard)
     - Pros: All on device, no PC required
     - Cons: Lose all game data and obbs, if they exist
- [Installation (ADB Bridge)](#adb-bridge)
     - Pros: Keep all game data, including obbs
     - Cons: Requires a (Windows) PC that supports .NET 6

## Standard
 - **⚠️ NOTICE ⚠️:** Using this method you will lose any data stored in `Android/data/<package name>` and `Android/obb/<package name>`. If there is any valuable data in these folders, back them up before you proceed

 - ⚠️⚠️Using this method WILL break BONELAB. Only use the ADB Bridge method when patching BONELAB.⚠️⚠️

0. Download the installer APK from the [releases](https://github.com/LemonLoader/MelonLoader/releases/latest).
1. Install the APK onto your device, you can do this on device, through ADB, etc.
2. On your device, open Lemon Installer
3. Choose your game from the list and select Patch
     - If your game does not show up in the list, either it's a really weird Unity version/build, or it's Java entry point doesn't have `UnityPlayerActivity` in the name.
4. Wait for the patch to finish, make sure your device doesn't turn off
     - Some games can take an absurdly long time to patch (dex specifically). I don't know why, just wait
5. When prompted about the ADB Bridge, choose No
6. When asked to uninstall the game, choose Yes
7. When asked to install the game, choose Install, and once it's installed, choose Done.
8. If the game was successfully patched, the patch button should just say "Patched"
9. Start the game, depending on the size of the game, the first boot can take from 1 to 20+ minutes. Be patient, and hope it doesn't crash.

## ADB Bridge
 - **⚠️ NOTICE ⚠️:** Apparently people can't follow instructions well, but if you use this method, I recommend at minimum backing up the folder `Android/data/<package name>` in case something goes wrong.

0. Download the installer APK and ADB Bridge from the [releases](https://github.com/LemonLoader/MelonLoader/releases/latest).
0. Connect your device to your PC with a USB cable, making sure USB Debugging is enabled and your PC is trusted.
1. Install the APK onto your device, you can do this on device, through ADB, etc.
2. On your device, open Lemon Installer
3. Choose your game from the list and select Patch
     - If your game does not show up in the list, either it's a really weird Unity version/build, or it's Java entry point doesn't have `UnityPlayerActivity` in the name.
4. Wait for the patch to finish, make sure your device doesn't turn off
     - Some games can take an absurdly long time to patch (dex specifically). I don't know why, just wait
5. When prompted about the ADB Bridge, choose Yes
     - ⚠️ Do **NOT** click `Use Standard Uninstall` on the next screen that pops up, this will revert to the standard method, which will remove all game data and obb files.
6. On your PC, open the ADB Bridge (using `LemonADBBridge.exe` if that isn't obvious)
7. Under `Available Devices`, choose your device and select `Confirm Device`
     - After a bit, it will say `COMPLETED+DISCONNECTED`
8. Once done, a installation prompt will appear on your device, choose Install
9. If the game was successfully patched, the patch button should just say "Patched"
10. Start the game, depending on the size of the game, the first boot can take from 1 to 20+ minutes. Be patient, and hope it doesn't crash.

### QUEST USERS: Post-installation notice
Oculus will give you popups after installation and usually after starting the game about how it has been modified and warn you of potential risks. LemonLoader itself is entirely open-source and won't steal your account or get you banned.
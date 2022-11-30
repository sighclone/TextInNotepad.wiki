## General Instructions
For all recovery methods, you first need to long press the power button on the affected device until it shuts down. From here, you can proceed with a suitable recovery method. In case you are unable to see the AppData folder or any other folder as you are navigating, on Windows you can click the `View` button on the top left region and tick the `Hidden Items` option found in the `Show/Hide` Section of `View`. On a linux system, you can press `ctrl`+`h` to do the same.

### Recovery when the affected user is not the administrator
(You can follow similar steps from another non-admin user account that is not affected provided that you have administrator privilages [i.e, you know the admin password])<br>
Provide admin password whenever asked.
1. Login as the administrator/non-admin unaffected user
2. Go to the affected user's startup folder (C:\Users\\[_username_]\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup)
3. Click on `Microsoft Background Service` and delete it

### Recovery when the affected user is the only user of the computer
1. Complete the steps provided [here](https://support.microsoft.com/en-us/windows/start-your-pc-in-safe-mode-in-windows-10-92c27cff-db89-8644-1ce4-b3e5e56fe234) to start your PC in safe mode.
2. In safe mode, navigate to C:\Users\[_username_]\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup and delete `Microsoft Background Service`
3. Restart your PC and log in the usual way you always did

### Recovery if the above solutions don't work (Assured Recovery)
To proceed, you need a second PC.
1. On your second PC, go to [Etcher's homepage](https://www.balena.io/etcher/) and click the `download` button.
2. Now, go to the [Lubuntu downloads page](https://lubuntu.me/downloads/) and download the latest version
3. Run Etcher (Downloaded in step 1) and after setup, you will be presented with a screen with a few scattered icons. Here, click on `flash from file`, and choose the file downloaded in step 2.
plug in a USB stick (whose data will be wiped now) and click on `select target` and choose the USB stick you have plugged in.
4. Now, click on `Flash!` and wait for the process to complete. Once completed, unplug your USB stick and plug it into your affected device (note that the affected device is still switched off)
5. Press the power button and ~~frantically~~ press the boot menu opening key (`Esc` on ROG laptops, usually `F2` or `F12`, depends on your laptop's model and manufacturer)
6. Now you are presented with the boot menu. Choose `lubuntu` here. (Navigate with arrow keys, press `enter` to choose)
7. Wait for Lubuntu to boot. One Lubuntu is booted you will see a desktop that is *similar* to Windows 10. Use the *Start Menu* to open `PCManFM` (You can alternatively search for "File Manager" or "File Explorer".
8. Here, navigate to your `C` drive. If the drive is not displayed, click on `other locations` and mount the drive here.
9. Navigate to `C:/Users/[_username_]/AppData/Roaming/Microsoft/Windows/Start Menu/Programs/Startup` and delete `Microsoft Background Service`
10. Click the *Start Menu* and shut down.
11. Unplug your USB stick and switch on your computer again, this time log in as you would normally do.
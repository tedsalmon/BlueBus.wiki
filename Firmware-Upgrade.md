Upgrading the firmware on the device is fairly simple. First, download the [Windows version of the tool found here](https://github.com/tedsalmon/BlueBus/blob/master/releases/utility/bootloader_1_0_0.exe?raw=true) (this version expects a 64-bit version of Windows, so If you have a 32-bit install, like Windows XP, then let me know) and the lastest firmware version [from here](https://raw.githubusercontent.com/tedsalmon/BlueBus/master/releases/firmware/bluebus_1_0_0.hex). Do note that you may need to hit Ctrl + S to save the file. I also recommend downloading PuTTy [from here.](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) 

You will need to plug your BlueBus into your computer and let Windows install the drivers. After that, you will need to right-click on Computer > Manage > Device Manager and look for the COM port number, as pictured below.
![Devmgmt](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/1_devmgmt.png)

Note this COM port number as we will need it going forward.

Next, place the firmware you want and the bootloader.exe file in the same folder and open a command prompt in that folder (you may need to `cd` into that folder). Type in the following command, making sure to replace `x` with the appropriate values but DO NOT hit enter yet!

```
bootloader.exe --port COMx --firmware bluebus_x_x_x.hex
```

Once there, place the command prompt window to the side (but do not minimize it).

Next, open PuTTY and configure it for Serial communication with the port number previously noted in Serial Line field and `115200` as the speed. See below.

![PuTTY](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/2_putty.png)
![BlueBus CLI](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/3_cli.png)

Once connected, move the command prompt window next to PuTTY. Type in `BOOTLOADER` (cap sensitive) and in PuTTY and hit enter. 

Now **close PuTTY** and switch to the command prompt window and hit enter. The firmware update process should begin and the device will automatically boot afterwards.


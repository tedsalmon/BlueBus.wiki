Upgrading the firmware on the device is fairly simple. First, download the [Windows version of the tool found here](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/bootloader_x64.exe), or [the Windows XP version of the tool found here](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/bootloader.exe) [or the macOS version here](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/bootloader). Do note that you may need to hit Ctrl + S to save the file. I also recommend downloading PuTTy [from here.](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) 

# Windows

You will need to plug your BlueBus into your computer and let Windows install the drivers. After that, you will need to right-click on Computer > Manage > Device Manager and look for the COM port number, as pictured below.
![Devmgmt](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/1_devmgmt.png)

Note this COM port number as we will need it going forward.

Next, place the firmware you want and the bootloader file in the same folder and open a command prompt in that folder (you may need to `cd` into that folder). Type in the following command, making sure to replace `x` with the appropriate values but DO NOT hit enter yet!

```
bootloader.exe --port COMx --firmware bluebus_x_x_x.hex
```

Once there, place the command prompt window to the side (but do not minimize it).

Next, open PuTTY and configure it for Serial communication with the port number previously noted in Serial Line field and `115200` as the speed. See below.

![PuTTY](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/2_putty.png)
![BlueBus CLI](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/3_cli.png)

Once connected, move the command prompt window next to PuTTY. Type in `BOOTLOADER` (cap sensitive) and in PuTTY and hit enter. 

Now **close PuTTY** and switch to the command prompt window and hit enter. The firmware update process should begin and the device will automatically boot afterwards.

# macOS

## First time only, after downloading the bootloader software linked above:

1. Open Terminal
1. Run:
```
 chmod +x ~/Downloads/bootloader
```

## Upgrade Process

First, plug the BlueBus into your machine and open `Terminal`. In Terminal, issue the following command to get the port for the BlueBus:

```
ls /dev/tty.usbserial-*
```

This should return one item. Make a note of the full path (copy it).

Now, run:
```
screen /dev/tty.usbserial-xxxxx 115200
```

Replace `/dev/tty.usbserial-xxxxx` with the actual full path you just copied.

In the new screen, hit enter and you should see the BlueBus version string.

Type in: `bootloader` and then hit enter.

Now, hit: `Ctrl + a` then `k` and when you see it prompt at the very bottom, hit `y`. That will exit screen back to the Terminal you were in.

Finally, ensure the LED on the BlueBus is blinking (signifying it is ready to receive firmware).

Now, run:

```
~/Downloads/bootloader --port /dev/tty.usbserial-xxxxx --firmware ~/Downloads/bluebus_x_x_x.hex`
```

Replace `/dev/tty.usbserial-xxxxx` with the path you copied before and `bluebus_x_x_x.hex` with the right file name.
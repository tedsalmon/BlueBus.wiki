# macOS

First, plug the BlueBus into your machine and open `Terminal`. In Terminal, issue the following command:

```
screen /dev/tty.usbserial* 115200
```

In the new screen, you should see the BlueBus version string.

The BlueBus is now ready to accept commands. Try help for the available command list.

# Windows 7, 8, 8.1, 10 (non-WSL)
Please [download PuTTY](https://the.earth.li/~sgtatham/putty/latest/w64/putty.exe).

Then:
1. Plug the BlueBus in

1. Hold down the "Windows Flag" key on your Keyboard, then hit `r` at the same time. Type in: devmgmt.msc into the small box that has popped up, then click `Ok`

1. Look under "Ports (COM & LPT)

1. Note the "COM" port number

1. Open PuTTY

1. Click on "Session" at the top left, then "Serial" (radio button on the right) then type in the COM number and for the speed use 115200

1. Click "Open"

The BlueBus is now ready to accept commands. Try `help` for the available command list.

# Troubleshooting
If you are not able to type into `PuTTY`, you're not seeing any "COM" ports, or if macOS is complaining that the "File does not exist", please read below.

## macOS
1. Try another cable. Many USB Micro-B cables are "Charge only", meaning that the data lines are missing, making it useless for data communcation.

1. If your BlueBus has Phillips screws on top, slightly loosen them off so you can better seat the USB cable.

## Windows
1. Try another cable. Many USB Micro-B cables are "Charge only", meaning that the data lines are missing, making it useless for data communcation.

1. If your BlueBus has Phillips screws on top, slightly loosen them off so you can better seat the USB cable.

1. Check the Device Manager
    1. Windows 10: Right Click the "Start" menu button > Device Manager
    1. All other versions: Hold the "Windows Key" on the keyboard then hit `r`. In the box that pops up, enter `devmgmt.msc` and hit enter
    1. Disconnect the BlueBus and reconnect it. If the screen DOES NOT refresh itself, then there is an issue with the USB cable.
    1. If the screen does refresh, look for any entry that might say `FT232R` or `USB Serial Converter`. If you see either of these entries, you need to [download and install the drivers](https://ftdichip.com/drivers/vcp-drivers/). I recommend the "setup executable" linked for Windows.
    1. After installing the drivers, reboot and try again.

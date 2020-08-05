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

The BlueBus is now ready to accept commands. Try help for the available command list.
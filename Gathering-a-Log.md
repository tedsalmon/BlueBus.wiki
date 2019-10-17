# macOS

First, with your BlueBus connected to the car, plug it into your machine and open `Terminal`. In Terminal, issue the following command to get the port for the BlueBus:

```
ls /dev/tty.usbserial-*
```

This should return one item. Make a note of the full path (copy it).

Now, run:
```
cd Downloads && screen -L /dev/tty.usbserial-xxxxx 115200
```

Replace `/dev/tty.usbserial-xxxxx` with the actual full path you just copied.

In the new screen, hit enter and you should see the BlueBus version string.

Type in `set ibus log on` and `set bt log on` to ensure we are logging all debug info.

Now, return to the cabin and perform whatever action you wish to log. 

When finished, come back to the laptop and hit `Ctrl + a` then `k` and when you see it prompt at the very bottom, hit `y`. That will exit screen back to the Terminal you were in.

Close Terminal and send `screenlog.0` from your Downloads folder via email. **Ensure that you delete the file afterwards**!

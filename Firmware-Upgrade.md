Upgrading the firmware on the device is fairly simple. First, download the firmware upgrade tool, available for [Windows (64-bit only, so no XP)](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/BlueBus_Firmware_Tool.exe),
[macOS (64-Bit)](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/BlueBus_Firmware_Tool_macos), and [Linux](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/BlueBus_Firmware_tool_linux).

# macOS / Linux First Run
If this is the first time you're running the firmware tool on macOS or Linux, you
will need to issue the following command in Terminal, where xxx is either
`_linux` or `_macos`
```
 chmod +x ~/Downloads/BlueBus_Firmware_Tool_xxxxxx
```

# Upgrade Process

First, plug the BlueBus into your machine and open the firmware tool. Ensure
you have a firmware .hex file available to upload to the BlueBus.

Let the firmware tool load up and then select the BlueBus COM port / device path
from the selection dropdown. If you have multiple options, unplug the BlueBus and
refresh the list, the one that is no longer there will be the one to select
once you plug the BlueBus back in.

![Select Device and Prepare Firmware Upgrade](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/firmware_tool/Firmware_Tool_2.png)

Let the tool report that it's connected, then click "Select firmware file..." and
browse to the hex file.

![Select Firmware File](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/firmware_tool/Firmware_Tool_3.png)

Once the hex file has been verified, click "Flash firmware"

![Ready To Flash](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/firmware_tool/Firmware_Tool_4.png)

The firmware will begin flashing

![Flashing](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/firmware_tool/Firmware_Tool_5.png)

Once the tool reports "Flash Complete" and the lights on the BlueBus stop blinking, you're done!

![Completed](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/firmware_tool/Firmware_Tool_6.png)
Upgrading the firmware on the device is fairly simple. First, download the firmware upgrade tool, available for [Windows (64-bit only, so no XP)](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/BlueBus_Firmware_Tool_v_1_4.exe),
[macOS (64-Bit -- Requires an Intel Mac running macOS 10.15 or newer)](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/BlueBus_Firmware_Tool_macos_v_1_4), and [Linux](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/BlueBus_Firmware_tool_linux).

# macOS / Linux First Run
If this is the first time you're running the firmware tool on macOS or Linux, you
will need to use the `Terminal` app to run the the follow command:

## macOS
```
 chmod +x ~/Downloads/BlueBus_Firmware_Tool_macos_v_1_4
```

## Linux
```
 chmod +x ~/Downloads/BlueBus_Firmware_Tool_linux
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

# Troubleshooting
If you're not seeing any options when you click "Select Device..." or if the option you have returns a "Timeout" error, please try the troubleshooting steps below.

## macOS
1. Try another cable. Many USB Micro-B cables are "Charge only", meaning that the data lines are missing, making it useless for data communcation.

1. If your BlueBus has Phillips screws on top, slightly loosen them off so you can better seat the USB cable.

## Windows
1. Try another cable. Many USB Micro-B cables are "Charge only", meaning that the data lines are missing, making it useless for data communcation.

1. If your BlueBus has Phillips screws on top, slightly loosen them off so you can better seat the USB cable.

1. Check the Device Manager
    1. Windows 10: Right Click Start > Device Manager
    1. All other versions: Hold the "Windows Key" on the keyboard then hit `r`. In the box that pops up, enter `devmgmt.msc` and hit enter
    1. Disconnect the BlueBus and reconnect it. If the screen DOES NOT refresh itself, then there is an issue with the USB cable.
    1. If the screen does refresh, look for any entry that might say `FT232R` or `USB Serial Converter`. If you see either of these entries, you need to [download and install the drivers](https://ftdichip.com/drivers/vcp-drivers/). I recommend the "setup executable" linked for Windows.
    1. After installing the drivers, reboot and try again.

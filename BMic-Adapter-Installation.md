# Foreword
The BMic -- BMW OE Microphone Adapter board is intended to allow usage of the OE mic with non-OE equipment, such as the BlueBus or any other device that expects a standard Microphone input. It is important to note that the BMW OE Mic outputs signals which are already amplified, so any pre-amp or gain settings that your device may have can distort the audio coming in.

# Pinout
The adapter board has a specific orientation: the five silver dots (two at each connector and one in the center) is the "top" of the board.

Top Right: Homelink Harness In

Top Left: Homelink harness out (to connect back to the homelink)

Bottom Right: Microphone harness input, or wiring directly to your device

Bottom Left: Connection to OE Microphone

# Installation

1. The first step is to carefully remove the sunroof control panel and locate the Homelink Adapter (white connector) and Microphone connector (black connector) from the harness. Now, ensure that the connector pins are facing up and that the keyways (the "leg") on both connectors are towards the bottom of their respective connectors and connect them. See the image below for a visualization.

    ![Board Connections](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/bmic_install/bmic_install_1.jpg)

1. Next, connect the supplied jumper wires with the connector pins facing up, which should have the yellow wire towards the bottom most pin on each set of pins.

    Route the first wire (bottom right) to the Microphone, and connect the cable with the yellow cable closets to the keyway, which is on the left hand side (circled in red below).

    ![Microphone Connection](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/bmic_install/bmic_install_2.jpg)

1. If equipped, connect the last jumper cable into the Homelink, ensuring that the yellow wire is closets to the keyway, which is on the right (circled below in red).

    ***If a Homelink unit is not installed, you should still connect the second set of jumper cables to the BMic unit in order to prevent the exposed pins from shorting on the body, or anything else.***
    ![Homelink connection](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/bmic_install/bmic_install_3.jpg)

When completed, everything should look as pictured below.
![Final](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/bmic_install/bmic_install_4.jpg)

If everything checks out, tuck the BMic unit into the headliner area on the right hand side to ensure that there are no clearance issues.
![Tuck the unit](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/bmic_install/bmic_install_5.jpg)

# Connection in the Trunk
Please note that I have not had a chance to verify that this is correct, but per TIS, the Microphone inputs are available at the 54-pin TCU connector in the trunk.

![54 Pin Connector](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/bmic_install/bmic_install_6.jpg)

On the E46, TIS indicates that pins 1 and 19 are the Microphone. 1 being negative and 19 being positive. If connecting to a BlueBus unit, you'll want to wire the negative to the top mic pin and the positive to the lower mic pin.

Pins 1 and 19 are on the left hand side of the connector:
![X13599](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/bmic_install/bmic_install_7.jpg)
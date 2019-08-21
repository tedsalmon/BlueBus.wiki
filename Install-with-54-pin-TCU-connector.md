# Preface
As of Revision C of the BlueBus, provisions have been added to allow you to use the unit as a TCU emulator. This means that you can take phone calls in any radio state, even if it's off, and it will automatically pause playback to allow you to take the call. 

Over the course of models and years, BMW used two different TCU connectors. The first is a 25 pin DB connector that looks like an old printer cable. This is found in many older vehicles, such as the E38/E39.

The other connector used was a black 54 pin connector, which was found in late model E39s, E46s, and the Z4. Unfortunately, the header side of the connector is NLA, so we must depin the existing wiring and place them in a connector that the BlueBus can accept. This guide will show you how to accomplish that.

The 54 pin connector will always be found in the trunk, and will usually be on the left hand side of the vehicle with all the other I.C.E. Go ahead and locate the connector first.

# Procedure

Now, find a small flat head screw driver to depress both tabs seen pictured below in the center of the housing:

![Connector Housing](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/54_pin_install/1_remove_housing.jpg)

As you press those down, pull on the wires to slide the contact housing out. After a couple of minutes, you should have them apart. If you're having trouble, try using one of your nails to hold one clip, while pulling the wires taut with the same hand. Use your other hand to release the other tab.

![Housing Removed](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/54_pin_install/2_housing_removed.jpg)

Now, you will find that the grey housing slides on the black one. Slide them all the way apart:

![Slide Apart](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/54_pin_install/3_slide_apart.jpg)

Now, take note of the pin number indicators on the housing:

1-18:

![One Through Eighteen](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/54_pin_install/4_pins_one_through_eighteen.jpg)

19-36:

![Nineteen through thirtysix](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/54_pin_install/5_nineteen_through_thirtysix.jpg)

37-54:

![ThirtySeven Through FiftyFour](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/54_pin_install/6_thirtyseven_through_fiftyfour.jpg)

Next, inspect the markings on the provided six pin connector. The side colored in silver (top) has pins one through three, and the black (bottom) side has four through six.

![Top Side](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/54_pin_install/8_top_side.jpg)

![Bottom Side](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/54_pin_install/9_bottom_side.jpg)

Now, find a small pick tool, like the one pictured below and use it to press down and out on the large opening that reveals the individual wires:

![Pin Tool](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/54_pin_install/pin_tool.jpg)

Insert the pick exactly where shown below on the six wires of interest and push down and out. Use your fingers to pull the wire taut while pull it out of the housing. Repeat for all six wires.

![De-pin](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/54_pin_install/7_depin.jpg)

# Pin Mapping

Closely inspect the six pin connector provided to find the number guides (1, 3, 4, 6). Use the table below to uninstall the wire from the 54 pin connector (TCU) and into the BlueBus. Take note of the fact that each wire only slides in one way as the contacts have a "key" that slides into a "keyway". You'll know the wire is installed once you hear it click and it can no longer be pulled out.

I have done my best to ensure that the table below is accurate for all vehicles, but you should really check [TIS](https://www.newtis.info/tisv2/a/en/) to ensure that I'm right.

**WARNING: If any of the wires removed from the 54 pin connector are either: All Brown (Ground), Thick Red mixed with another color (12v), or Wire and red with yellow specks (IBus), _YOU HAVE THE WRONG WIRE_**. All the wires you'll be removing are passive signals that carry no current, so they will all be 24 AWG or so. If you're doubting yourself, send me a picture of your connector once it has been populated but before plugging it into the BlueBus.

| TCU | BlueBus | Signal                   |
|-----|---------|--------------------------|
| 51  | 1       | Telephone -> Radio Mute  |
| 19  | 2       | Microphone Negative      |
| 38  | 3       | Telephone Audio Negative |
| 33  | 4       | Telephone On             |
| 1   | 5       | Microphone Positive      |
| 37  | 6       | Telephone Audio Positive |

Here's what the connector should start to look like as you work your way through the wires:

![Populated](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/54_pin_install/10_installed.jpg)

# Finishing

Once all wires are mapped, go ahead and slide the six pin connector into the BlueBus with the silver side of the connector facing up. Be careful not to install it upside down as nothing will work right:

![Done](https://t3ddftw.s3.us-east-2.amazonaws.com/BlueBus/wiki/54_pin_install/11_done.jpg)
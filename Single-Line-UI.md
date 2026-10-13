## The CD53, CD54, Multi-Information Radio (Monochrome Nav), IRIS and Multi-Information Display (MID) UI

These radios share a single line of text, so BlueBus uses the same "single line" menu system on all of them. The line can show one of four views:

* **Metadata**: The currently playing Title - Artist on Album. "Bluetooth" is shown when nothing is playing and "Paused" when playback is paused.
* **OBC**: Coolant temperature and true vehicle speed (see below)
* **Settings**: Scroll through and edit the BlueBus settings
* **Devices**: Scroll through the paired device list and switch devices

The MID has its own soft-key layout and is covered separately below. Everything else on this page applies to all of the radios.

## CD53 / CD54 / MIR / IRIS Buttons

Button 1: Play / Pause. Shows "No Device" if nothing is connected.

Button 2: Cycles the main display: Metadata -> Off ("Bluetooth") -> OBC -> Metadata. While in Settings this is the `"Ok"` / `"Edit"` / `"Save"` button. While in Devices it connects to the displayed device.

Button 3: Answer / End call. Pressing it twice within half a second while not on a call toggles the phone's voice assistant (Siri / Google Assistant). Requires `Handsfree: On`.

Button 4: Settings mode on / off (See below for details)

Button 5: Devices mode on / off. Shows the paired device name (` *` = currently connected). Use the arrow keys to scroll through the paired device list and press Button 2 to close the active connection and connect to the displayed device.

Button 6: Pairing on / off. Turning pairing on disconnects the active device.

Left action button (RND): Not Mapped

Right action button (SCAN): Not Mapped

Left triangle: Previous track. Scrolls backwards in Settings and Devices mode.

Right triangle: Next track. Scrolls forwards in Settings and Devices mode.

Press and hold the left or right triangle to rewind or fast-forward, if your device supports it.

### Steering Wheel (MFL) Buttons

Next / Previous: Same as the right / left triangle, including scrolling in Settings and Devices mode.

R/T (Voice) button, with `Handsfree: On`:

* Press: Answer / End a call. When not on a call and in Bluetooth mode, toggles Play / Pause.
* Hold: Toggle the phone's voice assistant

R/T (Voice) button, with `Handsfree: Off`: Toggles Play / Pause.

### BoardMonitor with a Monochrome Nav

If you have a BoardMonitor (BMBT) paired with a monochrome navigation computer, the BMBT play / pause button toggles playback. All other BlueBus controls are on the radio buttons listed above.

## Multi-Information Display (MID)

The MID shows the single line of text at the top and BlueBus soft-keys along the bottom.

### Main Menu

* `> ` / `||`: Play / Pause
* `Meta`: Cycles the main display: Metadata -> Off ("Bluetooth") -> OBC -> Metadata. While in OBC mode the `Back` button returns to the metadata display.
* `Settings`: Open the Settings menu
* `Devices`: Open the Devices menu
* `Pair`: Pairing on / off. Turning pairing on disconnects the active device.
* `MODE`: Leave the BlueBus UI and return to the radio

The telephone `<` and `>` buttons on the MID skip to the previous / next track whenever BlueBus is the active source, even if the BlueBus UI is not on screen.

### Settings Menu

* `Back`: Return to the main menu
* `Edit` / `Save`: Begin editing the displayed setting / save the displayed value
* `<` / `>`: Scroll through the settings, or through the values of the setting being edited

### Devices Menu

* `Back`: Return to the main menu
* `Con`: Close the active connection and connect to the displayed device
* `<` / `>`: Scroll through the paired devices (` *` = currently connected)

## Settings

### Usage

1. Use the arrow buttons (or `<` / `>` on the MID) to scroll through the current Settings and their values.

1. To alter a particular setting, press "2" (`"Ok"` button) or `Edit` on the MID.

1. Use the arrow buttons to alter the value of the setting until you have the desired value displayed.

1. Press "2" (`"Ok"` button) or `Save` on the MID to save the currently displayed value for the Setting. "Saved" is displayed briefly.

1. Repeat the process for all desired Settings and press "4" (or `Back` on the MID) to exit Settings mode.

The settings list wraps around, so scrolling backwards from the first setting takes you to the last.

### OBC Display

* The OBC display shows you the coolant temperature and true speed (speed of the vehicle without BMW's ~10% optimism) in the units your vehicle is configured for (Fahrenheit, Celsius, MPH or KM/h). For example `C:88 S:62`.

* On the MID the display reads `Coolant:88 Speed:62`. If your Light Module reports the oil temperature (Oil does not work on the E39 M5, E46, E52, E83, E85 or E86) the display changes to `C:88 O:95 S:62`.

### Available settings

The settings are listed in the order they appear.

* **Metadata**: Display the metadata on the screen. Chunk: Scroll in the same manner as FM radio data, Party: Scroll letter by letter, Off: Display "Bluetooth" at all times.

* **Autoplay**: Begin playback as soon as the bluetooth device connects. Default: Off

* **DSP**: If your vehicle is equipped with the DSP Amplifier, select whether to use the digital or analog input (coaxial or six-pin connector). Default: Default (Whatever your radio is coded to do). Shows `DSP: Not Equipped` and cannot be edited if no DSP amplifier is detected.

* **Lower Vol. On Reverse**: Automatically lower the volume while in Reverse gear or while the parking sensors (PDC) are active. Default: Off

* **DAC Volume**: Set the gain of the BlueBus analog audio output in 1dB steps from +12dB to -24dB. The higher you go, the more "clipping/distortion" you may experience. This does not apply to users making use of the digital audio output on the BlueBus. Default: -10dB

* **Handsfree**: Enable / Disable Calling. Note that this will also disable the connectivity LEDs. Default: On

* **Mic Gain**: The gain of the microphone audio. The lower the number, the less sensitive the microphone will be. Default: -23dB for HW 1.x and 0dB for HW 2.x

* **Call Vol. Offset**: This setting defines how much louder the call audio should be when a call comes in. This is NOT compatible with "Call Mode: TCU". The best way to set this setting is to place a call, then count the number of pushes to the Volume Up button on the Steering wheel to attain the most comfortable volume for the call. That value should be used as the offset. Range: 0 to 15.

* **Call Mode**: Selects how call audio reaches the amplifier or radio. NOTE: Not available for HW 1.x users because it isn't necessary to toggle it.
  * Default (Recommended): Route call audio over the regular CD Changer audio path when BlueBus is the active source, and over the Telephone audio wires (TCU mode) otherwise.
  * TCU: Always pipe call audio over the Telephone audio wires. Use this if you use the digital coaxial S/PDIF audio path (`DSP: Digital`) and do not have the analog six pin connector.
  * No Mute: Like Default, but BlueBus never pulls the Telephone Mute line.
  * Analog: Like Default, but if the DSP input is set to Digital, BlueBus temporarily switches the DSP to the analog input for the duration of the call. Preferred over TCU when both the coaxial and six pin connectors are wired.

* **Comfort Blinks**: Set how many blinks you would like when using one-touch blinkers (1 to 8). Default: 1 (vehicle default, one-touch blinkers disabled)

* **Parking Lamps**: Keep the parking lamps lit while driving with the headlights off (Angel Eyes on the E39, side markers on all other vehicles). Front: Front lamps only. Front + Rear: Front and rear lamps. NOTE: Does not work on the E46, E83, E85 or E86. This feature may impair your ability to alter the in-vehicle dimmer while it's active.

* **Home Lights**: Convenience lighting controlled through the Light Module.
  * Welcome: Turn on the lights when the car is unlocked with the remote. The lights turn off when the driver's door is opened or after a timeout.
  * Follow: Turn on the lights when the driver's door is opened after the ignition is turned off (Follow Me Home).
  * Both: Enable both Welcome and Follow.
  * Default: Off

* **Comfort Lock**: Lock the doors at 10km/h, 20km/h or do not lock them at all. Default: Off

* **Comfort Unlock**: Unlock the doors when the engine is shut off (Pos 1), or when the key is to be removed (Pos 0). Default: Off

* **PDC**: Display the parking sensor (PDC) distances while the sensors are active. Cluster: Show the closest distance in the instrument cluster. Radio: Show the closest distance and the four individual sensor readings on the radio display. Both: Show on both. Distances are shown in cm or inches depending on the vehicle's unit setting. Default: Off

* **About**: The Firmware version is reported along with the Serial Number and build date for the unit. Read only.

* **Clear Pairings**: Clears all previous pairing records on the BlueBus side. Press `"Ok"` / `Edit`, scroll to "Press Save" and press `"Ok"` / `Save` to confirm. "Unpaired" is displayed once complete.

## Notes:

* BlueBus will automatically pause the music source when the radio is turned off

* When turning on pairing mode, any existing Bluetooth connection is terminated

* When fast-forwarding or rewinding, it's possible that nothing will happen when you hold the Next / Prev buttons. If this is the case, your device does not support track seeking.


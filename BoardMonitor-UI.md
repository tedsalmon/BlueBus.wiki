# Playback / UI Control:

Left triangle: Last Track

Right triangle: Next Track

Left and right Triangle: Play/Pause

Press and hold the left or right triangle to rewind or fast-forward, if your device supports it.

Preset button 1: Play/Pause

![Display Button](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/dispbutton.jpg) - Enable BlueBus menu. Pressing it again hides the BlueBus menu (and hands the screen to the Carphonics / Video Module, if one is installed).

Right knob (press): Select the highlighted menu item. While on the Dashboard, a press returns you to the main menu.

TEL button: Answer / End call. When not on a call, a long press toggles the phone's voice assistant (Siri / Google Assistant). Requires `Handsfree: On`.

## Steering Wheel (MFL) Buttons

Next / Previous: Next / Last Track

R/T (Voice) button, with `Handsfree: On`:

* Press: Answer / End a call. When not on a call and in Bluetooth mode, toggles Play / Pause.
* Hold: Toggle the phone's voice assistant

R/T (Voice) button, with `Handsfree: Off`: Toggles Play / Pause.

# Header Area

The header of the BlueBus screen shows the currently connected device name (or "No Device"), the playback status (`> ` or `||`), the optional temperature (see `Temps` under the UI settings) and the optional true speed (see `True Speed` under the UI settings). The main title area shows the currently playing Title - Artist - Album, or "Bluetooth" when metadata is off or playback is paused.

# Main Menu
The main menu has three entries: Dashboard, Devices and Settings. The `Menu` setting under `Settings > UI` chooses whether the Main Menu or the Dashboard is shown when BlueBus starts.

# Dashboard Menu
The dashboard menu displays the currently playing song metadata (Title, Artist and Album). "- Not Playing -" is shown when paused with no metadata available.

When `Dash. OBC` is enabled under `Settings > UI`, the dashboard also shows the battery voltage (`B:13.8v`) and the ambient (`A:`), coolant (`C:`) and oil (`O:`) temperatures, in the units your vehicle is configured for. Values that your vehicle does not report are omitted.

Use a tap of the right knob on the board monitor to exit this menu.

# Devices Menu
This menu is used to pair a new device or connect to another previously paired device.

* `Pairing: On` / `Pairing: Off`: Toggle pairing mode. Turning pairing on disconnects the active device.
* `Clear Pairings`: Clears all previous pairing records on the BlueBus side.
* Paired device list: The currently connected device is marked with a `*`. Select a device to close the active connection and connect to it.
* `Back`: Return to the main menu

# Settings Menu

Settings are changed by selecting them. Each press cycles to the next value and saves it immediately.

## About
FW: Current firmware (Software) version

Built: Week and year the unit was provisioned

S/N: Serial Number, starting from 1

## Audio
* Autoplay: Begin playback as soon as the bluetooth device connects. Default: Off

* Volume: Set the gain of the BlueBus analog audio in 1dB steps from +24dB to -24dB. Please note that the higher you go, the more "clipping/distortion" you may experience.
 Please also note that this does not apply to users making use of the digital audio output on the BlueBus. Default: -10dB

* DSP: If your vehicle is equipped with the DSP Amplifier, select whether to use the digital or analog input (coaxial or six-pin connector). Default: Default (Whatever your radio is coded to do)

* Vol. Rev (Volume in Reverse Management): Automatically lower the volume while in Reverse gear or while the parking sensors (PDC) are active. Default: Off

## Calling
* Handsfree: Enable / Disable Calling. Note that this will also disable the connectivity LEDs. Default: On

* Mic Gain: The gain of the microphone audio. The lower the number, the less sensitive the microphone will be. Default: -23dB for HW 1.x and 0dB for HW 2.x

* Vol. Offset: This setting defines how much louder the call audio should be when a call comes in. This is NOT compatible with "Mode: TCU". The best way to set this setting is to place a call, then count the number of pushes to the Volume Up button on the Steering wheel to attain the most comfortable volume for the call. That value should be used as the offset. Range: 0 to 15.

* Mode: Selects how call audio reaches the amplifier or radio. NOTE: Not available for HW 1.x users because it isn't necessary to toggle it.
  * Default: Route call audio over the regular CD Changer audio path when BlueBus is the active source, and over the Telephone audio wires (TCU mode) otherwise. Recommended.
  * TCU: Always pipe call audio over the Telephone audio wires. Use this if you use the digital coaxial S/PDIF audio path (`DSP: Digital`) and do not have the analog six pin connector.
  * No Mute: Like Default, but BlueBus never pulls the Telephone Mute line.
  * Analog: Like Default, but if the DSP input is set to Digital, BlueBus temporarily switches the DSP to the analog input for the duration of the call. Preferred over TCU when both the coaxial and six pin connectors are wired.

## Comfort
* Lock: Lock the doors at 10km/h, 20km/h or do not lock them at all. Default: Off

* Unlock: Unlock the doors when the engine is shut off (Pos 1), or when the key is to be removed (Pos 0). Default: Off

* Blinkers: Set how many blinks you would like when using one-touch blinkers (1 to 8). Default: 1 (vehicle default, one-touch blinkers disabled)

* Park Lts. (Parking Lights): Keep the parking lights lit while driving with the headlights off (Angel Eyes on the E39, side markers on all other vehicles). Front: Front lamps only. Both: Front and rear lamps. Does not work on the E46, E83, E85 or E86. *NOTE*: This feature may impair your ability to alter the in-vehicle dimmer while it's active.

* PDC: Display the parking sensor (PDC) distances while the sensors are active. Cluster: Show the closest distance in the instrument cluster. Screen: Show the closest distance and the four individual sensor readings on the radio display. Dual: Show on both. Distances are shown in cm or inches depending on the vehicle's unit setting. Default: Off *NOTE*: Only cluster display is currently implemented

* Home Lts. (Home Lights): Convenience lighting controlled through the Light Module. Default: Off
  * Welc (Welcome): Turn on the lights when the car is unlocked with the remote. The lights turn off when the driver's door is opened or after a timeout.
  * Fol. (Follow Me Home): Turn on the lights when the driver's door is opened after the ignition is turned off.
  * Both: Enable both Welcome and Follow Me Home.

## Navigation
These settings are only useful on vehicles with a navigation computer and are sent to the navigation computer directly.

* Autozoom: Automatically zoom the map based on vehicle speed. The selected value is the minimum (closest) zoom level used when stationary or at low speed; the map zooms out as you speed up. Values are shown in metric (100m to 10km) or imperial (125yd to 5mi) based on the vehicle's unit setting. Default: Off

* Auto Map: Automatically switch the navigation screen to the map. Default: Switch as soon as BlueBus starts. 20km/h / 30km/h / 50km/h: Switch once the vehicle reaches that speed. 5 min / 10 min: Switch after that amount of time. Off: Never switch automatically.

* Range Nav: When enabled, BlueBus asks the navigation computer to route to the nearest fuel station once the remaining range reported by the cluster drops below 15L. Default: Off

* Silent Nav: Silence the spoken navigation instructions. Default: Off

## Time
* Time: Source for the vehicle clock. Manual: Do not set the clock. iPhone: Set the clock from the connected iPhone (HW 1.x only). GPS: Set the clock from the navigation computer's GPS time, using the DST and Zone settings below.

* DST: Add one hour for Daylight Saving Time when using GPS time. Off or +01:00.

* Zone: The time zone offset from UTC applied to GPS time. Each press moves to the next zone.

* The current GPS date and time are shown below the settings, or "No GPS signal" if none has been received.

## UI
* Menu: Which menu should be defaulted to, the main menu or dashboard.

* Metadata: Display the metadata in the main area, where "Bluetooth" is displayed. Chunk: Scroll in the same manner as FM radio data, Party: Scroll letter by letter, Off: Display "Bluetooth" at all times.

* Temps: Display the temperatures in the headers. Possible options are Coolant, Ambient and Oil (Oil does not work on the E39 M5, E46, E52, E83, E85 or E86). Default: Off

* Dash. OBC: Display the battery voltage and temperatures in the Dashboard. Default: Off

* BMBT Off: Select whether or not to have the Monitor shut off automatically after the vehicle reaches 5km/h. Pressing any button on the BoardMonitor turns it back on. Default: Off

* Lang: The UI language. Auto follows the vehicle's language setting. Available languages: English (EN), Estonian (ET), German (DE), Italian (IT), Russian (RU), Spanish (ES), Polish (PL), French (FR) and Dutch (NL). Default: Auto

* True Speed: Display the true vehicle speed (speed of the vehicle without BMW's ~10% offset) in the header, in the units your vehicle is configured for. Default: Off

# Telephone
With `Handsfree: On`, BlueBus provides the navigation computer's Telephone screens:

* Dial: Enter a number with the knob and press the TEL button on the BoardMonitor to dial. The Dial screen is opened with the TEL button or from the navigation computer's telephone menu.
* Directory: Browse the phone's address book, eight contacts per page. Contacts with more than one number let you pick which one to dial.
* Top 8: The phone's favourites.
* Last Dialed: Scroll forward from the Dial screen to step through recently dialed numbers.

Contacts are read from the phone over Bluetooth (PBAP), so the phone must allow BlueBus access to its contacts. Pressing the MENU button on the BoardMonitor leaves the Telephone screens.


### Notes:
* If you keep getting thrown back to the main navigation menu when using BlueBus after 8 seconds, please ensure you're using the Display button (![Display Button](https://s3.us-east-2.amazonaws.com/t3ddftw/BlueBus/wiki/dispbutton.jpg)) to enable the BlueBus menu.

* BlueBus will automatically pause the music source when the radio is turned off

* When turning on pairing mode, any existing Bluetooth connection is terminated

* Headless mode: If your vehicle has a navigation computer but the BoardMonitor has been removed, the `SET HEADLESS ON` terminal command lets you control BlueBus from the steering wheel instead. A press of the R/T button emulates the BMBT MODE button to switch sources, and a hold of the R/T button toggles pairing mode when no device is connected (or the voice assistant when one is). See [Accessing the Terminal](Accessing-the-Terminal).

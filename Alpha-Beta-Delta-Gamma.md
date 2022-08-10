**DIMENSIONS**

Approx: 1530mm (h) x 1460 (w) x 650 (d)

**Power Requirements:**

1 x 240v socket. Approx power draw 2a.

**SHIPPING LIST:**

2 x Flight Cases containing Oscilloscopes, electronics and cables.

1 x Case containing Wooden plinth and framework elements, plus small hand tools.







**EQUIPMENT LIST FOR INSTALLATION:**

4 x Gould Advance 250 Oscilloscopes.

1 x Spare Gould Advance 250 Oscilloscopes.

1 x Mac Mini:

1 x Motu Ultralite Mk3 Audio interface

1 x Hollow Wooden Shelf. 1400mm (w) x 600 (d) x 80 (h)

1 x Framework consisting of BR Aluminium Profiles.

1 x Mac Keyboard and Mouse

1 x Mini Screen





8 x BNC Cables with BNC to Phono and Phone to 1/4" Jack adapters






Displaying my EEG data on four analogue oscilloscopes.


Equipment Involved:

**Computer:**
Mac Mini (2011) running Touchdesigner Build 12380
The patch will run on any post 2011 Mac or PC.

**8 Channel Audio Interface**

Currently using a MOTU Ultralite Mk3 Firewire.
This can be any audio interface that uses DC coupling. These include MOTU and Presonus Studio interfaces.


**Arduino Uno **
(running patch to be added to repository)

**Mains Relay Switch **
(SF Innovations Mains Switch Widget)


The idea is that all the electronics and power distro are contained within the plinth.

**Mains setup:**

An IEC distro block provides power to the Mac Mini, Audio interface and to the relay switch.

The oscilloscopes are plugged into a second distro block that plugs into the relay switch.
This means that the power for the oscilloscopes can be controlled from the Touchdesigner patch.
This is done for two reasons.

1) To time the oscilloscopes coming on and off at specified times.
2) If the installation crashes, no audio will go to the oscilloscopes. 
Leaving the oscilloscopes on with no signal going to them can damage them. 
So the default setting should be that the oscilloscopes are turned off until the installation turns them on.

**Other Connections**

Ideally, the computer should be connected to the internet via a wired ethernet connector.
This allows the computer to be managed remotely via Teamviewer.

Mac Mini to MOTU Ultralite via a firewire 800 to 400 cable.

Mac Mini to Keyboard and Mouse via USB

Mac Mini to Screen via HDMI to mini HDMI cable.

Mac Mini to Screen via USB (screen power)


**REMOTE MANAGEMENT**

The Mac Mini user name is Marcus, The password is 1212

The Mac Mini has been set up with Teamviewer, so it can be remotely managed.
Password hint: Glasgow






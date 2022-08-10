**EQUIPMENT LIST FOR INSTALLATION:**

Mac Mini:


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






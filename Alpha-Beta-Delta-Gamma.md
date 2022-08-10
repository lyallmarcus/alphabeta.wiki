Displaying my EEG data on four analogue oscilloscopes.


Equipment Involved:

**Computer:**
Mac Mini (2011) running Touchdesigner Build 12380

**8 Channel Audio Interface (using a MOTU traveller w firewire)**
This can be any audio interface that uses DC coupling. These include MOTU and Presonus Studio interfaces.


Arduino Uno 
(running patch to be added to repository)

Mains Relay Switch (SF Innovations Mains Switch Widget)


The idea is that all the electronics and power distro are contained within the plinth.

Mains:
An IEC distro block provides power to the Mac Mini, Audio interface and to the relay switch.

The oscilloscopes are plugged into a second distro block that plugs into the relay switch.
This means that the power for the oscilloscopes can be controlled from the Touchdesigner patch.
This is done for two reasons.

1) To time the oscilloscopes coming on and off at specified times.
2) If the installation crashes, no audio will go to the oscilloscopes. 
Leaving the oscilloscopes on with no signal going to them can damage them. 
So the default setting should be that the oscilloscopes are turned off until the installation turns them on.







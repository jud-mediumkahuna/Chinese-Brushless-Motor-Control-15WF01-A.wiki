Welcome to the Chinese-Brushless-Motor-Control-15WF01-A wiki!

The plan is to make a good, smart, brushless controller from a cheap, stupid, Chinese one but first we're going to collect/learn everything about how to use the Chinese controllers as they are. I'll add some images soon but here's some general information on how to figure out the wiring and how to set the battery voltage to any value (not just the standard values).

Chinese controllers all have different assortments of plugs and jacks (connectors) attached to a fat wad of wires coming out of one end of the controller box and don't seem at all consistent but, there are some things they all have in common:

There are usually five thick (14-10 gauge) wires. Two, the red and the black, are for battery plus/power and minus/ground respectively. The other three (usually blue, green and yellow) are for the three motor legs/phases. The big red and black wires are permanently connected to the battery and the big phase wires are permanently connected to the three big wires from the motor (more about motor wires below).
While there is a lot of variation in various connectors/plugs/jacks there's some consistency in the wire colors regardless of what connector they go to. 
All the black wires are Ground and are connected directly to the big black wire inside the controller.
All the solid red wires (no stripe) are Power/Battery Plus (24 to 48 Volts) and connect to the big red wire inside the controller. Some controllers have +5 Volts, also, on red wires but, red is almost always power of some kind and should never be hooked or switched to black.

There is usually a separate connector with five wires for the motor position/hall sensors. These wires are Ground (black), +5 Volts/Sensor Power (often red with a white stripe), and three sensor signal wires which are the same colors as the big motor phase wires (usually blue, green and yellow). These are permanently connected to the motor if the motor has position/hall sensors. Many Chinese controllers won't work with motors that don't have position sensors (sensorless motors).

There are two wires which are supposed to connect to the Key Switch (Power Switch, Ignition Switch). These will be red and NOT black (usually orange or pink, sometimes yellow). Connecting Red to Orange or Pink powers up the circuitry in the controller so these are connected to the key or power switch along (along with a red wire).  There are usually other connectors with the same color (orange or pink) and black. These are for accessories which get turned on by your key/power switch. Typically you connect orange and black to a DC to DC converter that makes 12 Volts from switched battery power (24 to 48 volts that's gone through your power switch) to power 12 Volt accessories. Connectors with orange or pink and black are called Switched Power or Converter. Don't ever connect Switched Power (orange or pink) to black. Sometimes the switched power wire (orange or pink) is on a connector with the throttle wires (see below) and maybe the brake wire (see below). This connector is called the Integrated Connector and is intended to connect to a combination throttle with integrated power and brake switches.

There are usually connectors with red and black wires for things that get battery power that's always on (not switched). These are often called Display, Charge or Security/Theft and are used for measuring/displaying the battery voltage (gas gauge), charging the battery or determining if the unit has been disconnected (stolen). Don't ever connect red to black.

Three wires are for connecting the throttle: One is Black (Ground), one is usually Brown, Gray or Red (+4.3 Volts) and the last is usually White (throttle signal). Originally, these wires were connected to a potentiometer (and a couple of fixed resistors) with the white (Throttle Signal) wire connected to the wiper of the potentiometer. This makes a signal that varies from about a Volt to 3.3 Volts as you turn the throttle. Now a days, throttles use a magnet (that moves when you turn the throttle) and a Hall Effect sensor chip (SS39ET) which emulates (makes the same signal as) the old potentiometers did. These wires are on their own three wire connector or on the Integrated connector, along with, the Key Switch, Brake and/or some other signals that go to buttons and switches that are part of the throttle unit. The throttle signal (White wire) connects to an analog input on the micro-controller in the control.

Connecting the Key Switch/Switched Power wire (usually orange or pink) to Battery Plus (red) supplies battery power to a DC to DC converter inside the controller that makes 12 to 15 Volts at a maximum of about 120 mill-amps (0.120 Amps) This 12 - 15 Volt power is used to drive the gates of the Power FETs (the Chinese call them "Tubes") and connect to a 5 Volt linear regulator (78L05) to make 5 Volts (100 mill-Amps max) to power the micro-controller, the motor position/Hall effect sensors and the throttle (throttle power goes through a diode to drop it down to 4.3 Volts). The 12 and 5 Volt power produced is just barely (or not quite) enough power for the controller's needs so don't try to use it for anything else. 

Some controllers have a connector called Display that provides power, serial data and/or tachometer pulses for an LCD display.
 
All the remaining wires (that aren't black, red, brown, orange etc. described above) are digital inputs to the micro-controller that cause it to perform various functions. These functions (described below) are invoked by connecting these digital inputs to Ground (black) so, there are usually one or two of these digital input wires on a connector with a black wire. Be careful not to connect a non-digital (the wires described above) signal wire to ground. You can put a 1K ohm resistor in series with your button/switch to be safe. Typical functions may include:

Brake, usually green with a white or yellow stripe. Connecting this wire to Ground (black wire) causes the motor to stop regardless of throttle setting or Cruse setting. Some Chinese controllers claim that Brake causes regenerative braking but, I've yet to see a Chinese controller that actually does useful regenerative braking (charges the battery a little when you invoke the brake) because of the way the FETs are controlled causes the control to be so inefficient in general that it wastes more power than it generates. I've seen a Chinese controller where the brake signal goes to an analog input on the micro-controller in the control. This could allow for variable braking but I've never seen an analog brake sensor (like the throttle) that would also be required for true variable braking. I haven't finished picking apart the circuit and its possible, I'll find, that the brake gets stronger the longer its applied.

Cruse, usually light blue wire. Connecting this wire to a black wire and releasing the throttle causes the motor to continue to run at the speed of the last throttle setting. Brake or further throttle movement disengages cruse.

Forward/Reverse, usually two wires, usually yellow and blue. Connecting one wire to Ground causes forward motor direction and the other causes reverse. If the control has this function then connecting both or neither wire to Ground (black) causes the motor not to run at all (so this has to be hooked up correctly).

Three Speed, usually two wires, usually yellow and blue. Connecting one of the two wires, the other or none to black (Ground) causes the motor to run at low, medium, or high speed at maximum throttle. Chinese controllers vary as to what combination invokes what maximum speed so you'll have to try all combinations to find out which is high speed (there's no need for medium or low speed IMHO).

Speed Limit, usually grey wire. Connecting this digital input wire to Ground (black) causes the motor to run at about half speed at maximum throttle. This is the same as setting the Three Speed function to Medium.

Reset, usually green. Momentarily connecting this to Ground (black) resets the micro-controller.
 


  







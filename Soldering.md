## Soldering jumpers

With each side decided flip the pcbs as most of the soldering will be done on the underside.

First there is a set of bridge pads under the Pro Micro and each encoder/5-way, bridge then with a bit of solder.

![pads to bridge](https://github.com/Painterman/Cardinal/assets/10121222/b50c7c5a-5e35-434d-881d-538b7e1e5c02)

## Soldering underside

Next step is to solder the diodes, each of the diodes has the diode symbol and you should solder accordingly. They are really tiny so be careful but there’s enough space around then to solder without much o a problem. 

![diodes](https://github.com/Painterman/Cardinal/assets/10121222/4ff5ea0d-7440-43a5-8bc4-5fd0191254a7)

Next step will be soldering the choc hot swap sockets, there’s only one orientation in which they will fit. For easier soldering I recommend pre-tinning the pads and then rest the soldering iron on the pad, it should flow and fuse without much problem.

Next the on/off switch, should press-fit and stay in place to solder, otherwise use a bit of tape or tweezers to hold it in place.

Next is the sockets for the Pro Micro and display, or solder directly if you like

Next is the rotary encoder, the cutout will alow it to latch onto the pcb and it’s a tight fit, with a bit of pressure should stay put and don’t move around.

Finally on the underside solder the battery connector, with the positive pin being the lower, its also marked on the silkscreen but be really carefull wih it, you could end up with a dead Pro Micro.

	WARNING, BE MINDFULL OF THE ORIENTATION OF YOUR BATTERY AND BATTERY CONNECTOR.

With the underside of the pcb done you can flip the pcb around and finish the soldering on the other side.

## Soldering upper side

On top od the pcb you only need to solder the 5-way switch and the reset switch.

The reset switch is also really small and optional, you could also use a key binding on ZMK firmware or bridge the pads with tweezers. If you did solder the diodes this shouldn’t be any harder.

Last to solder is the 5-way switch. To correctly orientate it look at the underside of it and loot at the 2 boss they have under, one is bigger than the other, it should be oriented downward. Solder the big pads around for support and last the contact pins.

![all soldered](https://github.com/Painterman/Cardinal/assets/10121222/f169cd46-28c9-4479-a76b-b34c6538c9ac)

## Finishing touches

Now you can put your switches and keycaps, they should fit snugly, if not you can add a bit of double side tape under each switch to hold then better in place. Connect the battery, place under the Pro Micro and insert it in its place and add the case or non slip feet to the pcb.

WARNING, BE MINDFULL OF THE BATTERY POLARITY

Congrats! You should have now a fully built Cardinal, ready to receive firmware.



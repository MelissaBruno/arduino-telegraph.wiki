The rest of the circuit consists of adding the button switch, piezo buzzer, and the photoresistor.

**Again, the schematic, Figure 3, shows the Arduino pins in reverse order as Figure 4. Pay attention to which connections you are making on your own board.**

<p align="center">
<img src="http://i.imgur.com/0d8Vy3z.png">
<br>
<b>Figure 3: Schematic</b>
</p>

### The Photoresistor

* Connect one side of the photoresistor to ground, and the other end to ground through a 10 kΩ resistor. Between the photoresistor and 10 kΩ resistor, place a wire going to the Arduino analog pin `A0`.

### The Piezo Buzzer

* Connect one pin to ground, and the other to Arduino digital pin 7.

### The Button

* Place the button across the bridge of the breadboard as shown in Figure 4. Connect one pin to power, and the other to Arduino digital pin 8, with a 220 Ω drop-down resistor going to ground.

<p align="center">
<img src="http://i.imgur.com/FeQHeSb.png">
<br>
<b>Figure 4</b>
</p>
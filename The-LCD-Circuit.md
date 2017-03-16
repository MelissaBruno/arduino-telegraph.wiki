The circuit is not overly complex, but the LCD requires a lot of pin connections, so I will initially go over that by itself. The LCD contains 16 pins for power and communication, 14 of which go to a controller chip inside and 2 that go to the actual display itself.

The documentation for our LCD can be found [here](https://www.arduino.cc/documents/datasheets/LCDscreen.PDF).

<p align="center">
<img src="https://github.com/MelissaBruno/arduino-telegraph/blob/master/media/led_pins.PNG?raw=true">
<br>
<b>Pins for the LCD (<i>"Specification of LCD Module"</i>)</b>
</p>

**It is important to note that on both the Arduino and the LCD, the pins in the schematic (Figure 1) are in reverse order from the physical order depicted in Figure 2 for readability purposes, so I will be referring to the pins by name as shown in Figure 1. Pin `LED+` is shown at the bottom of the schematic, but is located at the top pin given the orientation of the display in Figure 2.**

<p align="center">
<img src="http://i.imgur.com/OwJ1xcW.png">
<br>
<b>Figure 1: Schematic for LCD</b>
</p>

1) The `LED+` and `LED-` pins go to the display and power it's backlight, so `LED-` connects to ground, and `LED+` connects to power through a 220 Ω resistor.

2) Pins `DB0-DB7` are used to send character data to the display. The LCD can operate in either 4 or 8-bit mode. For this project we will only be using 4-bit mode. Connect `DB7`, `DB6`, `DB5`, and `DB4` to the Arduino's digital pins 2, 3, 4, and 5, respectively.

3) Now go to the `E` pin, which is the enable pin. This will enable writing data to the LCD. Connect it to the Arduino's pin 11.

4) The read and write, pin `R/W` goes to ground. This puts the controller register in read or write mode, however in this project we will only be writing to the LCD.

5) The register select, pin `RS`, controls where the characters will appear on the screen and goes to the Arduino's pin 12.

6) `V0` allows the contrast of the LCD screen to be adjusted and connects to the middle pin of a potentiometer. While we are here, connect one of the outside pins of the potentiometer to power, and the other to ground.

7) Finally, `Vss` and `Vdd` power the chip, so connect `Vss` to ground and `Vdd` power through a 220 Ω resistor.

<p align="center">
<img src="http://i.imgur.com/pHbXPgn.png">
<br>
<b>Figure 2</b>
</p>
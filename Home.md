# Introduction
### Defining the Telegraph
The telegraph is a form of digital, long-distance communication developed in the mid 1800's. In essence, it is a device where the sender of a message presses on the operator key of the telegraph. This act completes a circuit, which in turns sends an electrical signal across a cable to a receiver. When the signal reaches the receiving end, an embossing pen applies pressure to sheet of paper for the duration of the signal. Holding down the key for a brief moment results in a "dot" on the receiver's paper, while holding it down creates a "dash".

Because a binary code of dots and dashes could be sent, one of the telegraph's developers, Samuel Morse, created Morse Code. Morse Code assigned combinations of dots and dashes to letters and numbers. Because Morse Code came to be internationally accepted and used, the receiver could translate the coded message back to English. Eventually, experienced operators could translate the message just by listening to the length of audible clicks that the receiver made, so eventually some paper receivers were replaced with one that created more pronounced clicking sounds.

<p align="center">
<img src="http://i.imgur.com/ZMVoOiR.jpg">
<br>
<b>A telegraph with a dark wooden operator key.</b>
</p>

### Converting it to an Arduino
The Arduino Telegraph mimics a telegraph by allowing a user to 'tap' Morse Code to an Arduino and displays the message on an LCD. Instead of tapping a key to complete a circuit, the key is used to expose a photoresistor to light. The photoresistor is initially covered, sending a low voltage to the Arduino, and returns a higher voltage when exposed. The time in which it is exposed is measured, and depending on the length of this time, is recorded as a dot or a dash. When the user is completed with a letter, holding it open for an extended period of time sends the letter to be matched to it's English counterpart. That letter or number is then printed to an LCD.

To make the system more robust, a back button was added to delete the previous entry. A piezo buzzer is also audible when the photoresistor is exposed. This is to mimic the receiver clicks that operators could use to decode the message.

**The following pages will guide you through my project (also on the sidebar):**

[Components](https://github.com/MelissaBruno/arduino-telegraph/wiki/Components)

[The LCD Circuit](https://github.com/MelissaBruno/arduino-telegraph/wiki/The-LCD-Circuit)

[The Rest of the Circuit](https://github.com/MelissaBruno/arduino-telegraph/wiki/The-Rest-of-the-Circuit)

[The Code](https://github.com/MelissaBruno/arduino-telegraph/wiki/The-Code)

[Resources](https://github.com/MelissaBruno/arduino-telegraph/wiki/Resources)

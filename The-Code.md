Now that all the proper connections have been made, it's time to code them. This project utilized three libraries. Two were created by me to help control the display and create Morse Code from photoresistor values to print to the LCD. The third is Arduino's LiquidCrystal library that comes with the Arduino software.

To start, you will see two files for each library: a .h file and a .cpp file. The .h file is the header file, and contains constants and essentially declares the public and private functions found in the library, whereas the .cpp file actually contains the definition of those functions. In the .cpp file is the real source code of the library's functions that will be compiled in C++.

## LiquidCrystal

Arduino's LiquidCrystal library allows an Arduino to control LCD displays based on the JHD659 chip in our LCD, however it is also compatible with others such as the Hitachi HD44780 chipset, which is found on most other LCDs. It gives us functions to turn on and off the display, display a constant or blinking cursor, move the cursor, etc. Arduino's reference for the library can be found [here](https://www.arduino.cc/en/Reference/LiquidCrystal). However, we will be utilizing some LiquidCrystal functions in our own library so that we can control the LCD in the manner we want.

## Control

Control is a library that I created to give some specific control to the LCD. Also, the LCD is initialized here.

### Lines 5-7

Before functions can start being written, `#include` allows us to utilize the function of other libraries. `#include "Arduino.h"` basically allows the application to be recognized by the operating system and is at the top of all out libraries. `#include "LiquidCrystal.h` will allow us to use all the functionality of the LiquidCrystal library. Finally, we need to include the header for our own library, `#include "Control.h"`.
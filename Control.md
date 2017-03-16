Control is a library that I created to give some specific control to the LCD. Also, the LCD is initialized here.

We will be keeping track of the cursorPosition to move it forward and back, adjusting it's location if it needs to move up or down a row, print to the LCD, and deleting the previous entry with a backspace.

### Lines 5-7

Before functions can start being written, `#include` allows us to utilize the function of other libraries. `#include "Arduino.h"` basically allows the application to be recognized by the operating system and is at the top of all out libraries. `#include "LiquidCrystal.h` will allow us to use all the functionality of the LiquidCrystal library. Finally, we need to include the header for our own library, `#include "Control.h"`.

```
#include "Arduino.h"
#include "Control.h"
#include "LiquidCrystal.h"

LiquidCrystal lcd(12, 11, 5, 4, 3, 2);
int cursorPosition, cursorRow;
```

### Lines 9-10

These are variables we will be using throughout the class. Line 9 initialized an object of the LCD class called `lcd`, which we can use LiquidCrystal library functions on. The arguments for that object defines what pins we will be communicating with on the Arduino.

### Lines 12-23

Line 12 defines an object of the Control class. This is was will be called on when we initialize it in our source code. The `SETUP` function defines where our cursor begins and uses a few LiquidCrystal functions to begin using our LCD. `lcd.begin(16, 2);` defines the size of the LCD. Ours has 16 columns and 2 rows. `lcd.cursor();` is what displays a line on the display where our cursor is currently at.

```
ControlClass::ControlClass(){
}

/*
 * Setup for LCD and cursor
 */
void ControlClass::SETUP(){
  lcd.begin(16, 2);             // Declares the size of the LCD (column, row)
  lcd.cursor();                 // Displays a cursor line and cursor position
  cursorPosition = 0;
  cursorRow = 0;
}
```

### Lines 28-37

These are just called "getters/setters", and are needed because we will be utilizing them in later functions of this library.

### Lines 42-93

This part contains functions that move the cursor forward or backwards and increments or decrements the row that the cursor is on while updating `cursorPosition` and `cursorRow`. It contains `backspace()`, which moves the cursor back one space and deleted any entry. Notice that when the cursor is moves in any directions, there are if-statements to check if the cursor is at the beginning or end of the row, so that it can move either up or down depending on what's appropriate.

```
void ControlClass::backspace(){
  if(getCursorPosition() == 0 && getCursorRow() > 0){
    decrementRow();
  }
  cursorBack();
  lcd.print(" ");
  lcd.setCursor(cursorPosition, cursorRow);
}
```

It also contains `printLetter(String letter)` which prints the String passed to it to the LCD using LiquidCrystal's print function.
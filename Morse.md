Morse is the library that builds a String of 0's and 1's and converts it to English letters and numbers.

### Lines 5-11

Again, we need to `#include "Arduino.h"` and our header file for this library. Then we define a String called `letter` and finally create a function for initializing an instance of this class.

### Lines 14-32

Here are functions to build a String of 0's and 1's. When `dot()` or `dash()` is called on a 0 or a 1, respectively, is added to the String `letter`. When an English letter is printed to the LCD, `letter` needs to be cleared of all entries so that it may build a new letter or number, so we have a `clearLetter()` function to "empty" it of it's current value.

```
/*
 * Adds a 0 to String letter
 */
void MClass::dot(){
  letter += "0";
}

/*
 * Adds a 1 to String letter
 */
void MClass::dash(){
  letter += "1";
}

/*
 * Removes all entries from String letter
 */
void MClass::clearLetter(){
  letter = "";
}
```

### Lines 38-153

Finally, we have one very long function `toMorseCode` constructed of if-statements. It compares the class variable `letter` to 36 Strings that are combinations of 0's and 1's. These Strings correlate to their alphabetical counterpart, so if `letter` matches, the function returns a String of that English letter or number.

For example, if `letter = "0111"`, then `toMorseCode` returns "J". This function will get passed to the Control library's `printLetter(String letter)` function to be printed to the LCD.

```
/*
 * Returns alphanumeric symbol that correlates
 * to morse code value in String letter
 */
String MClass::toMorseCode(){
  if(letter == "01"){
    return("A");
  }
  if(letter == "1000")...
```
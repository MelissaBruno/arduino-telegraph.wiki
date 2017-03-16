Here is the main class of our Arduino Telegraph, called "Midterm1" that I wrote to take user inputs in the form of photoresistor values, and convert it to Morse Code and display it on the LCD. It utilizes the Control and Morse libraries so that it can contains considerably less code than if I wrote all of the functionality in a single class.

Just like our libraries, we need to `#include` the headers of the libraries we want to use. In this instance, we only need two: Control.h and Morse.h. We also initialize objects of those classes, `control`, and `morse` to be used in our main, followed by numerous variables that will assist us.

### Lines 26-32

In the Arduino IDE, `setup()` is the portion of the code that is only ran once upon turning on. Here, we call `SETUP()` on our `control` object. As mentioned in the Control library, this initializes our LCD to the pins we need and defines the location of our cursor at the top left corner and displays it.

We also need to set the pin for our photoresistor, `sensorPin`, to A0, and specify that our button is attatched to pin 8 as an output. The two boolean flags are initially set to false and will eventually tell us when certain events have occurred.

### Lines 34-36

`loop()` is the portion of code that the Arduino will repeatedly execute after it completes `setup()`. Since the Arduino needs to constantly be reading the value of the photoresistor, we use `analogRead(sensorPin)` to specify that it should read the value of A0 and set it to `sensorValue`. It also needs to listen for the state of our back button, so we set `digitalRead` to pin 8 so that it is listening for any changes there as well.

### Lines 41-51

Now we are finally to creating a telegraph. Recall that we are using the amount of time that the photoresistor is exposed to determine if the user wants a 0 or a 1 (a dot or a dash). We can determine that time with the function `millis()`, which returns the time that has passed in milliseconds since the Arduino was first powered on. If the voltage being read from the photoresistor goes above 300, then it is exposed. The code calls on `millis()` and records that as `startTime`.

```
  /*
   * Measuring the time that the photoresistor is exposed
   */
  if(sensorValue > 300){
    startTime = millis();
    tone(7, 1250);
    flag = true;
  }
  if(sensorValue < 300 && flag == true){ 
    endTime = millis();
    noTone(7);
    timer = endTime - startTime;
    timeInSeconds = timer/1000;
    flag = false;
```

This if-statement also turns on the piezo buzzer. `tone(7, 1250)` is an Arduino function the defines pin 7 as the pin the piezo is connected to, and the frequency of the tone that it produces. our Boolean `flag` is also set to true. This indicates that a user has started an entry of a 0 or 1, and thus the timer, has been started.

Our next if-statement occurs when the photoresistor is covered again, so it only occurs if `sensorValue` drops below 300 and `flag == true`. The flag is important because otherwise this portion of code would always be executing when the telegraph is at rest and the photoresistor covered.

It also calls on  `noTone()` to end the piezo buzzer from sounding, and on `millis()` again, but sets it to `endTime`. By subtracting `endTime` from `startTime` we get the amount of time that has passed in the period that the photoresistor was exposed and divide it by 1000 to get a value in seconds set to `timeInSeconds`.

### Lines 53-61

When the photoresistor is covered again, it executes a couple additional tasks. First, it needs to look at `timeInSeconds` and decide what to do based on that value:

* If `timeInSeconds` is less than 0.3 seconds, it calls `dot()` on our `morse` object. Recall from Morse.h that this function adds a "0" to the String `letter`.

* If `timeInSeconds` is between 0.3 and 0.6 seconds, it calls `dash()` on our `morse` object. This adds a "1" to the String `letter`.

* If `timeInSeconds` is greater than 0.6, it indicates to the user than they are complete putting in entries of 0's and 1's and wants `letter` in morse.cpp to be printed to the LCD. Line 60 calls on `toMorseCode()`, which returns the appropriate English letter or number that matches `letter`. This is passed to Control's `printLetter` function, which in turn calls on the `print()` function from the LiquidCrystal library. Following this, it immediately calls on `clearLetter()` from Morse.h to reset `letter` for a new entry.

```
if(timeInSeconds < 0.3) {                             //If time is < 0.3s, a "0" is added to a String
      morse.dot();
    }
    if(timeInSeconds > 0.3 && timeInSeconds < 0.6){       //If time is > 0.3s and < 1s, a "1" is added to the String
      morse.dash();
    }
    if(timeInSeconds > 0.6){                              //If time is > 1s, morse code letter is printed to LCD
      control.printLetter(morse.toMorseCode());
      morse.clearLetter();
```

### Lines 63-67

The next two if-statements utilize functions from Control.h to move the cursor to the next position as is appropriate. If the cursor is at the end of the 16-column row, it needs to be moved to the next row and set to the first column.

### Lines 75-79

Finally, our Arduino is listening for the state of the back button to change. When it's state is HIGH, it calls on `backspace()` from Control.h. As mentioned in the library, this will delete the previous entry and move the cursor back one. Because the button I'm using can be held down, but I only wanted it to detect a single press, the flag and delay included in this portion of code is simply to allow a single press to move back one space at a time.

```
  /*
   * Backspace
   */
  if(switchState == HIGH){
    backFlag = true;
    delay(500);
    control.backspace();
    backFlag = false;
  }
```
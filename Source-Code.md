Here is the main class of our Arduino Telegraph. It utilizes the Control and Morse libraries so that it can contains considerably less code than if I wrote all of the functionality in a single class.

Just like our libraries, we need to `#include` the headers of the libraries we want to use. In this instance, we only need two: Control.h and Morse.h. We also initialize objects of those classes, `control`, and `morse` to be used in our main, followed by numerous variables that will assist us.

### Lines 26-32

In the Arduino IDE, `setup()` is the portion of the code that is only ran once upon turning on. Here, we call on `SETUP()` on `control`. As mentioned in the Control library, this initialized our LCD to the pins we need and defines the location of our cursor at the top left corner and displays it.

We also need to set the pin for our photoresistor, `sensorPin`, to A0, and specify that our button is attatched to pin 8 as an output. The two boolean flags are initially set to false and will eventually tell us when certain events have occurred.

### Lines 34-36

`loop()` is the portion of code that the Arduino will repeatedly execute after it completes `setup()`. Since the Arduino needs to constantly be reading the value of the photoresistor, we use `analogRead(sensorPin)` to specify that it should read the value of A0 and set it to `sensorValue`. It also needs to listen for the state of our back button, to we set `digitalRead` to pin 8 so that it is listening for any changes there as well.

### Lines 41-51

Now we are finally to creating a telegraph. Recall that we are using the amount of time that the photoresistor is exposed to determine if the user wants a 0 or a 1 (a dot or a dash). We can determine that time with the function `millis()`, which returns the time that has passed in milliseconds since the Arduino was first powered on. If the voltage being read from the photoresistor goes above 300, then it is exposed. The code calls on `millis()` and records that as `startTime`.

This if-statement also turns on the piezo buzzer. `tone(7, 1250)` is an Arduino function the defines pin 7 as the pin the piezo is connected to, and the frequency of the tone that it produces. our Boolean `flag` is also set to true. This indicates that a user has started an entry of a 0 or 1, and thus the timer, has been started.

Our next if-statement occurs when the photoresistor is covered again, so it only occurs if `sensorValue` drops below 300 again and `flag == true`. The flag is important because otherwise this portion of code would always be executing when the telegraph is at rest and the photoresistor covered. It calls on  `noTone()` to end the piezo buzzer from sounding, and on `millis()` again, but sets it to `endTime`. By subtracting `endTime` from `startTime` we get the amount of time that has passed in the period that the photoresistor was exposed and divide it by 1000 to get a value in seconds set to `timeInSeconds`.

### Lines 53-58

### Lines 59-67

### Lines 75-79
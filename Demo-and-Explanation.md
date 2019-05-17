YouTube link to the Video Demo (no sound): [https://www.youtube.com/watch?v=cA_aoSKxQdU&feature=youtu.be](https://www.youtube.com/watch?v=cA_aoSKxQdU&feature=youtu.be)
For a detailed explanation on the exact workings of the Smart Dumbbell Rack, [please see here.](https://github.com/387haidetloefflerproject/Dumbell-Cleaner/wiki/Our-Process)

# The Process
While connected to any Smart Racks, the central console constantly reads inputs from them to determine if the dumbbell is currently racked there or not. The LCD screen asks user to input a 2 digit weight in pounds using the keypad. Once 2 digits have been put in, the console checks to see if it currently connected to a weight of that value, if it is not, it asks the user to input a valid weight and then proceeds back to the default screen.

If there is a dumbbell of that value, the console reads the value coming from that connected Smart Rack, to determine if the dumbbell is there or not. The Smart Racks themselves are built to determine whether or not a dumbbell has been racked correctly, so the central console needs only read a simple high or low value, keeping the process simple and the same for each weight of dumbbell. If the dumbbell is not currently on its rack, the user is notified and told how long it has been off of the rack, in seconds for demo purposes. If the dumbbell is present, the user is told so and asked if they would like to first clean the dumbbell before use. By pressing the "A" button on the keypad, a signal is sent back to the Smart Rack and the cleaning cycle is started, while pressing any other button skips this process so the user can go retrieve their dumbbell immediately.

### Timing
When a dumbbell is removed from its Smart Rack, the signal changes from the Rack to notify the central console, and the console records the time this happens, based off of its internal clock. It then compares this time to the current time on the clock when later asked how long a dumbbell has been gone.

### The Connection
The central console is connected to each Smart Rack in the system by two wires, one an input pin to control the cleaning function of the two wires, and the other an output pin, which reads whether or not a dumbbell is currently on its rack.

### The LCD
![LCD](https://github.com/JLoeffler3/387-Final/blob/master/lcd.PNG)

The LCD setup is standard, and was set up following the instructions found here: [Arduino LCD]( https://www.arduino.cc/en/Tutorial/LiquidCrystalDisplay)
When you set up the LCD, make sure to adjust the potentiometer so that the screen brightness is at an acceptable level for the environment the device is in. Here is what your circuit should look like (from LCD tutorial): ![LCD Circuit](https://github.com/JLoeffler3/387-Final/blob/master/lcdcircuit.PNG)

### The Keypad
The 4x4 keypad was set up using the following instructions: ![Keypad](https://github.com/JLoeffler3/387-Final/blob/master/keypad.jpg)
They keypad works off of a matrix, with 4 rows and columns of wires, with all of the columns set to high, and all rows set to low. When a button is pressed, the row and column now touch, causing the column to also switch to low. This lets it find the column the button was pressed in. It then switches all of the columns to low, and runs a high signal through each row, one at a time, waiting for it to find the correct row by detecting a high signal coming from the same column as before due to the pressed down connection.
Here is what your circuit should look like (from Keypad tutorial):![Keypad Circuit](https://github.com/JLoeffler3/387-Final/blob/master/keypadcircuit.PNG)

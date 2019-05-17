# Issues
1. Triggering the clean function from the central console. While it does trigger, it will usually either turn off immediately or run indefinitely. This is most likely an issue with the connection between the Console Arduino and the Smart Rack Arduino, as the signals sometimes seem to change erratically, even when not prompted to. Possible solution: add debouncing to the signal checks.
2. The timer sometimes resets on its own accord, even when a dumbbell has not been placed back on the rack. This is again most likely an issue with the connection between the two Arduinos giving false positives. Possible solution: add debouncing to the signal checks.

# Challenges
1. I only had one Smart Rack prototype with which to test my design, so I could not fully test how well the console works with multiple Racks, however the code was designed in such a way to easily implement extra Racks, currently by copying specified code blocks for the new Rack.
2. The Arduino Uno does not have very many pins with which to attach things, and both the LCD and Keypad take many pins. If I was testing or using the Central Console with many Smart Racks, a larger Arduino would be needed.

# Future Improvements
Here are a few ideas I have for improvements to add in the future if I had more development time:
1. Add tracking into the dumbbells themselves wireless, so a dumbbell can be found even while not on its rack.
2. Allow reservations of a dumbbell using a password. The program already can handle passwords, as that it how it tracks which weights are connected to it.
3. Allow new Smart Racks to be connected directly through the physical hardware instead of through the code by simply plugging it in and adding the new weight through the central console.
4. Add a speaker and braille to the console to aid the visually impaired.
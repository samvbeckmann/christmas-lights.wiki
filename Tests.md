Version 1.1.0

# Test Protocol
A test file, named `test.c` will be provided that performs all of the following
tests. Verification that the tests have passed will be performed by a tester (human).  

The project will be considered functional when two separate testers verify the program
has passed all tests.

# Tests

## I. Piezo Speaker
#### A. Functions to Test
1. The speaker can play all the notes required for the tune "Jingle Bells".
2. The notes play the correct length of a beat.
3. The speaker is able to change from one beat to the next. 

#### B. Test Protocol
1. Play the 4 bars of "Jingle Bells".
    * Send the frequency and length of each consecutive note to the speaker.
    * Tester should confirm that the beginning of "Jingle Bells" is playing.

## II. LED Library
#### A. Functions to Test
1. The LED Library should be able to set the color of any pixel on the LED strip,
without changing any other pictures.
2. The LED Library should be able to update the display on the LED strip.

#### B. Test Protocol
1. Enable the "Rainbow Cycle" pattern on the strip.
    * Each pixel should be a slightly different color than the pixel previous to it,
such that all the pixels on the strip demonstrate the full range of color available.
    * At each timestep, every pixel should be updated to be the color of the previous pixel,
with wrap-around, such that the rainbow appears to be moving down the strip.

## III. Keypad Tests
#### A. Functions to Test
1. Pressing a button on the keypad turns the LED strip on, starting a pattern on the strip.
2. Pressing a new button stops the current pattern, and starts to display a new pattern on the strip.

#### B. Test Protocol
1. Push button `4` on the matrix keypad.
    * Ensure the "rainbow cycle" pattern is playing.
2. Push button `D` on the matrix keypad.
    * Ensure the current rainbow cycle pattern stops.
    * The LED strip should be off after pushing the button.

## IV. Pattern Tests
#### A. Functions to Test
1. The LED strip lights and speaker should be in sync when the "Jingle Bells" pattern is selected.
2. The "Christmas Lights" pattern should show slowly pulsing white pixels randomly to represent snowflakes.

#### B. Test Protocol
1. Run the "Jingle Bells" pattern.
    * Each time the LED strip changes, the speaker should play the next note in Jingle Bells.
    * The LED strip should be entirely colored in red, white, and green.
    * The notes produced by the speaker should match the tune of Jingle Bells.
2. Run the Christmas Lights pattern.
    * The LED strip should randomly light up pixels in white.
    * Pixels should change intensity smoothly, pulsing on and off.

## Signatures:
Tester 1: _________________________________

Tester 2: _________________________________
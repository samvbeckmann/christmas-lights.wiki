#User Guide

## Starting the Project
To start the LED light strip, simple plug int the USB cable from the TIVA board to any standard powered USB port.
The program should start running automatically. A green LED on the TIVA board indicates it is powered and running.

##Pattern Mapping
Push the following button on the matrix keypad to display the corresponding pattern:

* `1.` **Simple Chase:** Sends one pixel down the line at a time, in varying colors.
* `2.` **Theatre Chase:** Lights every third pixel, to create illusion of many pixels moving.
* `3.` **Ping-Pong:** One pixel bounces back and forth across the strip.
* `4.` **Rainbow Cycle:** Cycles through all the colors available, varying color across the strip.
* `5.` **Accumulator:** Pixels "fall" one at a time, until the strip is full of one color. Then a new color replaces them.
* `6.` **Simple Chase Rainbow:** A simple chase that goes through all the colors of the rainbow.
* `7.` **Rainbow Pong:** One pixel bounces back and forth across the strip, slowly moving throughout the rainbow.
* `8.` **Jingle Bells:** Various lights turn on to the tune of Jingle Bells, while the song plays softly in the background.
* `9.` **Snowflakes:** LEDs randomly pulse on and off slowly in a white color, to represent snowflakes.
* `0.` **USA:** Each pixel on the strip alternates between red, white, and blue for a patriotic pattern.
* `#.` **Tulsa:** The strip fills pixel-by-pixel with gold and blue.
* `*.` **Pac-Man:** A simple one-dimensional demonstration of pac-man is shown.
* `A.` **Rainbow:** The whole strip cycles through all the colors available.
* `B.` **Theatre Chase Rainbow:** Like theatre chase, but slowly moves through a rainbow.
* `C.` **Fiesta:** Lights pseudo-randomly flash in fiesta colors.
* `D.` **No lights:** Turns all LEDs off until another pattern is selected.
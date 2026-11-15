# Changelog

## License update (November 2026)

- LICENSE.md is now version 1.1. The design files aren't published, so the license now covers just the docs and boards I make: you can share the docs, install a board, and sell a Plus+ with one installed. The old wording about modifying the design and making your own boards is gone. Boards are only sold by me, and reselling a board on its own is still not allowed.

## First public release (October 2026)

- Taps the button for about 100 ms each time green turns on, and does nothing while green stays on or turns off.
- Blue check: a second digital transistor on the blue control line holds the tap off whenever blue is on, so white and cyan never press the button. This is what stops the white light loop.
- A resistor between the capacitor and the blue check, so the blue check doesn't pull the green LED down and white stays white.
- Pads: GREEN, BLUE, BTN, GND.
- Taps the base of the green and blue LED drivers on the LED board (PMC-WN-SUB-01-DK).
- Tested on my Plus+: green clears on the first blink, a press while disconnected gives nine white blinks and stops, red or blue on their own do nothing, pressing the button by hand works as normal, and there's no drain when idle.

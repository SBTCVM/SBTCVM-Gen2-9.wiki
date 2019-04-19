
### SBTCVM gen 2-9 Features:
* **Multiple Frontends** Pygame and curses frontends are available. Pygame frontend has more features, however.
* **6.5Khz 9-trit CPU** Is easy enough to grasp in its design, yet capable enough for some interesting programs and experiments to run.
* **19,683 18-trit words of memory.** Yes, that's ALL USED FOR RAM! _(18-trit words split between instructions and data. instruction word can be used for data storage as well.)_
* **SBTCVM Assembly v3:** Powerful assembler with code and variable libraries and an extensive compile-time variable system.
* **SSTNPL:** an advanced, goto-label-subroutine-based, abstracted, mathematics-centric, language with static 2-axis tables (with writable cells) and named integer variables, along with various conditional instructions, range iterators, random numbers, and extensive TTY support. Also Features in-line SBTCVM assembly support for the more brave.
* **Various demos. Including games!** including an interactive maze engine!
* **serial TTY emulation:** powered by a custom-built ternary text encoding called SBTCVM-BTT2. Pygame frontend features TTY color support.
* **Sound Chip emulation:** 4-voice, stereo, polyphonic sound. with included musicengine music playback system. _works in all frontends if pygame is installed._ [powered by fssynthlib](https://github.com/ThomasTheSpaceFox/Floored-Square-Simple-Synth/wiki/fssynthlib)

### pygame frontend only
* **Vector Plotter:** a nice vector-based mode provides easy drawing, with 19,683 colors!
* **Mouse Device:** all display modes feature support for a simple, 3-button mouse device. (with scroll wheel)
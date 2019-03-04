v2.1.0:
* All items in the [basic framework](https://github.com/SBTCVM/SBTCVM-Gen2-9/milestone/1) milestone should be finished.

Not sure when:
* **rewrite of curses frontend.** It's buggy, and not intuitive in the slightest.
  * proper 25x81 terminal emulation. perhaps output warning message when terminal is too small.
  * **ideal:** add a quit key combination that doesn't interfere with text input. _this could work around the obscure bug where running curses frontend from xas shell breaks terminals for some odd reason._
  * drop the status area. its no longer needed.
  * **optional:** look into ways to properly emulate extended color support using 256 and 24bit color escape codes. _(Ensure this is controlled by a setting.  Needed escape codes can cause junk to be outputted in some terminals.)_

* **Balanced ternary floating point in CPU** (9-trit exponent, 9-trit significand.)
  * **needs:** libbaltcalc will need support _(via a new **btfloat** class)_ for balanced ternary floating point. including taking separate significand and exponent as arguments, providing separate significand and exponent via methods, providing string representation, and (obviously) 2-way conversion from decimal floating points. along with appropriate integration with the existing integer implementation **btint**
  * **DRAFT** specification for Gen2-9 CPU support (incomplete) [SBTCVM-gen2-float-DRAFT.md](https://github.com/SBTCVM/SBTCVM-Gen2-9/blob/master/textdocs/drafts/SBTCVM-gen2-float-DRAFT.md)
  * For libbaltcalc work, please **DO NOT** push commits here, please see: [https://github.com/SBTCVM/libbaltcalc](https://github.com/SBTCVM/libbaltcalc)

_Note: This roadmap is incomplete, and should be used as a general guide only._ 

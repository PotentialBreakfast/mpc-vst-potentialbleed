# Changelog

## 1.4.0 (2026-12)
- Bigger buttons, easier to tap: every button, preset and switch on the screen is now at least 48 pixels each way (the size Akai recommends), and a switch now flips wherever you touch its box, its name included.
- Control names under knobs and switches are bigger (22 px) and easier to read from arm's length.
- Built and checked with Akai's MPC Plugin SDK 1.2.
- The sound, the Q-Links, your USER slots and saved projects are unchanged.
- MPC Sample: works as a Knob FX (firmware 1.4.0 or later, Custom Plug-In Support on). Knobs: Bleed, Source, Decay. With SHIFT: Tone, Chance, Output.

## 1.3.0 (2026-11)
- New **Hi-Fi** look (the fifth on the LOOK selector, from PotentialBox): walnut cheeks, a brushed charcoal faceplate, raised panels, domed knobs lit in the plugin's colour, moulded cream keys and green glass displays.
- The LOOK selector now has five looks: Print Plate, Night Rack, Colour Block, Vintage and Hi-Fi.

## 1.2.0 (2026-11-15)

- A fourth look, **Vintage** (Potential1200's late-80s drum-machine look), on the LOOK keys.

## 1.1.1 (2026-11-14)
- **Fixed: SAVE, then a USER slot, saved nothing.** One touch on the SAVE button reaches the plugin as two quick flips (on, then straight back off), so SAVE switched itself off before you tapped a slot. The second flip is now ignored: SAVE stays lit ("NOW TAP A SLOT") until you tap a slot, empty or full. Tap SAVE again to cancel.
- Sound, controls, saved projects and your USER slots are unchanged.

## 1.1.0 (2026-11)
- **USER presets.** A new USER page with 8 slots: tap **SAVE**, then a slot, to keep the sound you have now; tap a slot to bring it back. Filled slots read USER 1 to USER 8, empty ones EMPTY, and the slot you loaded last is lit. No typing.
- The slots are kept in a file beside your VST2 Plugins folder (`PotentialSuite Presets/PotentialBleed.txt`), so every project and every copy of the plugin sees the same slots, and updating the plugin keeps them.
- Use the same slot number in PotentialPatina, PotentialPunch, PotentialHeat and PotentialGrit to keep a chain of your own.
- **MANUAL page.** The plugin's manual is now on the MPC's screen: tap **MANUAL**, then the page buttons along the top (what it does, the controls, presets, the FX chains and their insert order, USER presets). The full PotentialSuite manual is on the [PotentialSuite page](https://github.com/PotentialBreakfast/potential-plugins).
- Ten parameters were added at the end of the list (Save User Preset, User 1 to User 8, Manual Page); saved projects open as before.

## 1.0.0

First release: eight generated bleed sources (WIRES, CABINET, SOUNDBOARD, TINES, STRINGS, CYMBAL, ROOM, BARS) struck by each hit, with BLEED, SENSE, CHANCE, DECAY, DUCK, GAPS, TONE, TICK, DRIFT, LISTEN, ROLL, presets, the four FX chain presets, and the three looks. No lookahead.

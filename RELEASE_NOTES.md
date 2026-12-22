Changes since 0.2.1:

- You can save and load states now. On the ColecoVision controller in port 1, hold keypad 7 for a second to save a state, or 9 to load it. On the first USB pad, hold ZL or ZR.
- A quick tap of 7 or 9 still switches rapid fire. A tap of ZL still puts the view back in the middle, and a tap of ZR still switches the scrolling.
- While you hold the key, the border turns yellow. Then it turns green when the state is saved, cyan when it's loaded, or red if it didn't work.
- The state goes next to the game as a `.state` file, one for each game. It holds the backup memory too, so loading a state puts the game's save back to what it was then.

It's made with PCE-GO by Alex Duchesne, from retro-go (GPL-2.0), in pico-pcePlus's copy (GPL-3.0), TinyUSB (MIT) and OGX-Mini's Xbox pad drivers (MIT). The plugin is under the GPL-3.0. The README and THIRD-PARTY.md have the full credits, and the source below has the changes made to PCE-GO.

Source: https://github.com/plasticbugs/parrot-plugin-pcengine/tree/v0.2.2

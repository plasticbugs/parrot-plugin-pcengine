Changes since 0.1.4:

- Fixes the full-screen flashes and most of the stray lines on consoles without the Super Game Module.
- When the console misreads a byte from the cart, the stray line or wrong colour it leaves now goes away by itself within a second or two.
- More USB pads work: Xbox 360, Xbox One and Series pads, and the Logitech F310 in either mode. Pads that showed up but never sent their buttons work now too. The Xbox pad support is ported from OGX-Mini (MIT).

It's made with PCE-GO by Alex Duchesne, from retro-go (GPL-2.0), in pico-pcePlus's copy (GPL-3.0), TinyUSB (MIT) and OGX-Mini's Xbox pad drivers (MIT). The plugin is under the GPL-3.0. The README and THIRD-PARTY.md have the full credits, and the source below has the changes made to PCE-GO.

Source: https://github.com/plasticbugs/parrot-plugin-pcengine/tree/v0.1.7

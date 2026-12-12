Changes since 0.1.7:

- Fixes 0.1.7, which had no memory left to start a game.
- Two players with any mix of controllers: the ColecoVision controllers in ports 1 and 2, and two USB pads. Player 2 is the second pad on a multitap.
- Hold Select (minus) on a USB pad and press R to make it player 2, or L to make it player 1. One pad is enough to be player 2.
- Each ColecoVision controller has its own rapid fire, with keypad 7 and 9.
- The Switch 2 Pro Controller works, plugged in with a cable.
- New USB pads work as soon as the cart's firmware knows them (firmware 1.17 and later), without a new version of this plugin.
- When the cart's light is turned off in the menu (firmware 1.18), it stays off while you play.
- Files stored on the card in more than 1,024 pieces open now.
- The plugin's folder on the card is /PC Engine now (it was /PCE). Games still open from anywhere on the card.

It's made with PCE-GO by Alex Duchesne, from retro-go (GPL-2.0), in pico-pcePlus's copy (GPL-3.0), TinyUSB (MIT) and OGX-Mini's Xbox pad drivers (MIT). The plugin is under the GPL-3.0. The README and THIRD-PARTY.md have the full credits, and the source below has the changes made to PCE-GO.

Source: https://github.com/plasticbugs/parrot-plugin-pcengine/tree/v0.2.1

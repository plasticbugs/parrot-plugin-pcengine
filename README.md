# PC Engine

This plugin plays PC Engine and TurboGrafx-16 HuCard games on the ColecoVision.

## Setup

Copy `PCE.CVP` into the `/PLUGINS` folder on the card. Put your `.pce` files in `/PC Engine`, or anywhere else on the card. Pick one in the menu to play it.

USB pads need a powered hub on the cart's USB port, because the cart can't power them. A Switch Pro Controller, an 8BitDo pad in Switch mode, or a plain HID pad works.

## Controls

On the ColecoVision controller:

- The joystick is the D-pad.
- Left fire is II, and right fire is I.
- Keypad # is RUN, and keypad * is SELECT.
- Keypad 2 and 8 move the view up and down by 8 lines.
- Keypad 4 and 6 move the view left and right, when a wide picture is shown at full size.
- Keypad 5 puts the view back in the middle.
- Keypad 1 switches a wide picture between squeezed to fit and full size.
- Keypad 3 switches between 192 lines at full size and all the lines squeezed to fit.
- Keypad 0 switches between smooth scrolling and scrolling by tiles.
- Tap keypad 7 to turn rapid fire on I on and off, and 9 for II. Each controller has a separate setting.
- On the controller in port 1, hold keypad 7 for a second to save a state, or 9 to load it. A quick tap still switches rapid fire. On port 2, 7 and 9 only switch rapid fire.
- The other keypad keys are on the controller in port 1.
- Press RESET on the console to go back to the menu, or hold both fire buttons and \* for 2 seconds (Select and Start on a USB pad).

On a USB pad:

- The D-pad or the left stick is the D-pad.
- The right face button is I, and the bottom one is II.
- The top face button is rapid I, and the left one is rapid II.
- Plus is RUN, and minus is SELECT.
- L and R move the view up and down.
- Tap ZL to put the view back in the middle, or ZR to switch the scrolling.
- On the first USB pad, hold ZL for a second to save a state, or ZR to load it.

## Two players

- Player 1 has the ColecoVision controller in port 1, or the first USB pad.
- Player 2 has the controller in port 2, or the second USB pad. Any mix works. Player 2 is the second pad on a multitap, so it works in games that support one.
- To make a USB pad player 2, hold Select (minus) on it and press R. To make it player 1, hold Select and press L. The other pad becomes the other player. With only one pad, this lets one person use the pad and the other a ColecoVision controller.

## Saves

- Games that save to backup memory work. The save goes next to the game, with the same name, so `Neutopia.pce` saves to `Neutopia.sav`. The cart writes it as the game changes it and when you press RESET.
- A save state holds the whole console. It goes next to the game as a `.state` file, one for each game.
- A state holds the backup memory too. Loading one puts the game's save back to what it was when the state was saved.
- While you hold 7 or 9 (ZL or ZR), the border turns yellow. Then it turns green when the state is saved, cyan when it's loaded, or red if it didn't work.
- The game stops for a moment while the state is saved or loaded, and the sound goes quiet.

## Notes

- The TV shows 192 lines. Most games draw 224 or 240, so the view starts in the middle. Use keypad 2, 8 and 5 to see the rest, or keypad 3 to squeeze every line in.
- Some games are wider than the TV's 256 columns. They start squeezed to fit. Keypad 1 shows them at full size, and 4 and 6 move the view.
- Smooth scrolling moves the way the game does. Scrolling by tiles moves 8 pixels at a time, but the picture updates more often. Try it when a busy screen looks slow.
- The TV shows 15 colors, two in each 8-pixel row. Busy screens lose some color.
- The sound plays the three loudest of the game's six channels, plus noise. Sampled sound, such as voices and some drums, doesn't play.
- Headered dumps, US dumps and Street Fighter II' work.
- CD-ROM and SuperGrafx games don't work.

## Credits

- PCE-GO by Alex Duchesne, from retro-go, under the GPL-2.0. It comes from HuExpress, Hu-Go! and Bero's PCE emulator.
- This copy of PCE-GO is from pico-pcePlus, under the GPL-3.0. The source is at <https://github.com/PicoPlus-devel/pico-pcePlus>
- TinyUSB by Ha Thach, under the MIT license. The source is at <https://github.com/hathach/tinyusb>
- OGX-Mini's Xbox pad drivers by wiredOpposite, OpenStickCommunity, Jason Skuby and Ryan Wendland, under the MIT license. The source is at <https://github.com/wiredopposite/OGX-Mini>
- The plugin itself is by Parrot Cart, under the GPL-3.0. Its source, with the changes made to PCE-GO, is linked next to its download.

PC Engine and TurboGrafx-16 are trademarks of their owners. This plugin isn't made or approved by them.

## Build it yourself

You need the Raspberry Pi Pico SDK 2.1.1, an Arm GNU toolchain, CMake,
Ninja, Python 3, sjasmplus and picotool. Releases are built with the Arm
GNU Toolchain 9-2019-q4 (GCC 9.2.1) and picotool 2.3.1. With those you get
the same file, byte for byte.

```sh
cmake -B build -G Ninja -DPICO_SDK_PATH=$HOME/pico-sdk
ninja -C build
```

This makes `build/PCE.CVP`. Copy it into the `/PLUGINS` folder on the card.

On Ubuntu, `tools/ci/setup.sh` installs the same tools that GitHub uses to
build each release.

`CART-README.md` is the text the cart shows on the plugin's page. It is
the start of this README.

## License

The plugin is under the GNU GPL, version 3 (`LICENSE`). `THIRD-PARTY.md`
lists the parts that came from elsewhere, and their licenses.

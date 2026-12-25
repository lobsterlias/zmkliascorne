# lias Corne: ZMK config

ZMK firmware config for my Eyelash Corne (nice!nano v2 + nice!view, wireless split).

![Keymap](keymap-drawer/eyelash_corne.svg)

## Flashing

1. Push a change, then open **Actions → Build ZMK firmware** and wait for the green tick.
2. Download the `lias_corne_firmware` artifact from the bottom of the run page.
3. Double-tap the reset button on a half, then drag its file onto the drive that appears:
   - left half: `lias_corne_left.uf2`
   - right half: `lias_corne_right.uf2`
4. `lias_corne_settings_reset.uf2` is only needed if the two halves stop finding each other. It wipes Bluetooth pairings, so re-pair afterwards.

## Things worth knowing

- **Screens:** the nice!view and the RGB LEDs share one power switch (pin P0.13). ZMK used to turn it off after 30 s idle whenever RGB was off, and saved that, so the screens stayed dead across restarts and reflashes. The switch is now held on permanently by `screen_power` in `config/eyelash_corne.keymap`. Don't remove it.
- **Space / Enter thumb keys:** tap for Space/Enter, hold for the Fn layer. While typing fast they always tap instantly.
- **Bluetooth:** uses the sturdier 1M radio mode. Don't force the connection interval; that caused the freeze and key-repeat spam.
- **No mouse support:** `CONFIG_ZMK_POINTING` is off so devices see a keyboard only, not a mouse. After changing it, forget the keyboard on each device and pair again.
- **Dependencies** are pinned to exact commits in `config/west.yml`, so builds don't change unless a hash is changed on purpose.

## Layers

- **QWERTY:** base layer
- **NUMBER:** hold the middle left thumb key
- **SYMBOL:** hold the middle right thumb key
- **Fn:** hold Space or Enter

The keyboard maker's original guide is in [README_EN.md](README_EN.md).

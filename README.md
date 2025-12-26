# Sofle Choc Pro – Layer-Based RGB Indicators (QMK + Vial)

This repository provides a **QMK firmware modification** for the **Keebart Sofle Choc Pro** that makes the **per-key RGB backlight reflect the currently active layer**, while remaining fully compatible with Vial for runtime keymap configuration.

The base layer (layer 0) remains fully controlled by Vial.  

Non-base layers automatically override the RGB colour to act as a clear visual layer indicator.

## How to use
1. Clone the Keebart fork of QMK: https://github.com/Keebart/vial-qmk-keebart
2. Copy the content of this repo to `vial-qmk-keebart\keyboards\keebart\sofle_choc_pro\keymaps\layer_rgb_vial`
3. Using [QMK MSYS](https://msys.qmk.fm/), build the firmware. For example: `make keebart/sofle_choc_pro:layer_rgb_vial`
4. Flash your Sofle Choc Pro (both halves!) with the new firmware.

## Features
* Layer 0 lighting remains configurable in vial
* When layer > 0 is selected, LEDs get set to the vollowing color with brightness matching that of layer 0:
    * 1: blue
    * 2: red
    * 3: yellow
    * 4: chartreuse
    * 5: green
    * 6: spring green
    * 7: cyan
    * 8: orange
    * 9: purple
    * \>9: white

## Provenance

This has been produced following the steps:
1. Copy the source code for the `vial` layout for the sofle choc pro keyboard from the keebart official repo: https://github.com/Keebart/vial-qmk-keebart/tree/b347f6bfb8b7f1f570bfe1a115b72cc77292e56f/keyboards/keebart/sofle_choc_pro
2. Modify `rules.mk` to enable [RGB MATRIX](https://docs.qmk.fm/features/rgb_matrix)
3. Implement [`rgb_matrix_indicators_user`](https://docs.qmk.fm/features/rgb_matrix#indicators) in `config.h` to set LED colour based off currently selected layer
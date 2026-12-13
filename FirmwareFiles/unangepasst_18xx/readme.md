# RC-18XX-UNANGEPASST firmware

[VIA · UNANGEPASST-18XX](via.json)

The [unangepasst keymap](keymaps/unangepasst/keymap.c) adds five transparent layers to the [default layout](keymaps/default/keymap.c).

In **Lighting → LED Indicator Options**, each indicator can follow a lock key or a layer (0–3).

## QMK

`qmk_firmware/keyboards/unangepasst_18xx/`

```sh
qmk compile -kb unangepasst_18xx -km default
qmk compile -kb unangepasst_18xx -km unangepasst
```

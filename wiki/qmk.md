# QMK firmware

`playbooks/qmk-setup.yml` installs the `qmk` CLI with its toolchains, clones `qmk_firmware` to `~/qmk_firmware` and the
keymap repository `nicenemo/franken-planck` (with `gh repo clone`) to `~/Projects/keyboards/franken-planck`, and points
`qmk` at the firmware tree ([ADR 0017](../adr/0017-qmk-firmware-for-the-planck-keymaps.md)). It needs `gh auth login`
of the user first.

```bash
ansible-playbook playbooks/qmk-setup.yml
qmk config -ro user.qmk_home                      # check
```

## Build

The keymap repository is a QMK userspace (`qmk.json` in its root, `qmk config user.overlay_dir`), so the `config.h` and
`rules.mk` next to each `keymap.json` are part of the build:

```bash
qmk compile -kb planck/rev6_drop -km macropad_angela          # Angela's macro pad
qmk compile -kb planck/rev6_drop -km angelas_franken_planck
qmk compile -kb planck/rev6_drop -km franken_planck
qmk userspace-compile                                         # all three
```

Do not build by JSON path (`qmk compile <file>.json`): that leaves out `config.h` and `rules.mk`. The Planck was bought
from Drop, hence `planck/rev6_drop`.

The firmware is written to `~/qmk_firmware/planck_rev6_drop_<keymap>.bin`. Flash it with `qmk flash` (put the board in
DFU mode with the reset key) or `dfu-util`.

To use a new Configurator export, replace the `keymap.json` of that keymap and set its `keyboard` field to
`planck/rev6_drop`. `qmk json2c <file>.json` converts an export to `keymap.c`.

## Update

```bash
git -C ~/qmk_firmware pull && qmk git-submodule     # newer QMK
git -C ~/Projects/keyboards/franken-planck pull     # newer keymaps
```

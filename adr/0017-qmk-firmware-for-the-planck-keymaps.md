# 17. QMK Firmware for the Planck Keymaps

* **Status:** Accepted
* **Date:** 2026-12-13

## Context

The keymaps of the Planck rev6 boards (Franken-Planck, Angela's Franken-Planck and Angela's macro pad) live in the
GitHub repository `nicenemo/franken-planck` as QMK Configurator JSON files with a `config.h` and `rules.mk` each. The
firmware has to be built on kos from those files, so the machine needs the `qmk` CLI, the toolchains and a
`qmk_firmware` tree. The Planck rev6 is an STM32F303 board, so it needs the ARM toolchain and `dfu-util` to flash.

## Decision

* `qmk-setup.yml` / `qmk-teardown.yml` install `qmk`, `qmk-udev`, `arm-none-eabi-gcc`, `arm-none-eabi-newlib`,
  `avr-gcc`, `avr-libc` (AVR boards such as the Planck rev4 and Pro Micro boards), `dfu-util`, `git` and `github-cli`.
* `qmk_firmware` is cloned from the official repository (shallow, with submodules) into `qmk_home`
  (`~/qmk_firmware`). It is not updated by later playbook runs, so a build does not change under you.
* The keymap repository is cloned with `gh repo clone` into `qmk_userspace_dir`
  (`~/Projects/keyboards/franken-planck`); an existing checkout is used as it is.
* The keymap repository is a QMK userspace (`qmk.json` in its root) and is registered as `user.overlay_dir`.
  Firmware is built with `qmk compile -kb planck/rev6_drop -km <keymap>`. A build from the JSON path was rejected: it
  does not use the `config.h` and `rules.mk` next to the JSON (audio, MIDI and RGB settings).
* The board is `planck/rev6_drop`, because the Planck was bought from Drop.
* The teardown removes the tool packages, the `qmk_firmware` checkout and `~/.config/qmk`, and keeps the keymap
  repository, which is the user's own work.

## Consequences

* **Positive:** a fresh machine builds the keymaps with one playbook run and `gh auth login`.
* **Negative:** `qmk_firmware` is large (the submodules) and only as current as the day of cloning; update it with
  `git pull` and `qmk git-submodule`. Keymap names may only hold lower-case letters, digits and underscores.

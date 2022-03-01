This is the page of the mux-icon script

mux-icon is a utility that shows a notification icon on your system tray with the vendor of the graphics card thats currently active on your system. The card is detected using OpenGL tool glxinfo. This tool was developed to allow users of computers / laptops with mux switches to know visually which graphics card is beign used and avoid for instance battery drain by accident.

## Dependencies

- [Bash](https://www.gnu.org/software/bash/)
- [glxinfo](https://dri.freedesktop.org/wiki/glxinfo)
- [YAD](https://github.com/v1cont/yad)

## Installation

You can install on your `/usr/local/bin` with this single line

```bash
curl -O https://raw.githubusercontent.com/h0m3/hybrid-utils/main/mux-icon;sudo mv -v ./mux-icon /usr/local/bin/mux-icon;sudo chmod +x /usr/local/bin/mux-icon
```

A [.desktop file](https://github.com/h0m3/hybrid-utils/blob/main/mux-icon.desktop) is also available so you can double click or add to your startup.

## Usage

Just call `mux-icon` on a desktop terminal emulator and the icon should appear on your system tray

## AMD and NVIDIA

Currently AMD and NVIDIA cards are supported.

## Intel

Currently I'm working in adding support for intel graphics but its not ready

## nouveau

Currently only the nvidia proprietary driver is recognized and i dont have plans to add support for nouveau

## other cards

I'll try to add any card that have enough demand or I have a specific need for. For now the planned support is for nvidia, amd and intel cards.
This is the page of the nvvk script

# nvvk

nvvk is a utility that switchs Vulkan driver based on the active card. The active card is detected using OpenGL tool glxinfo. Based on GL active card the vulkan drive is set. This tool was developed after I encounter a problem where you have multiple vulkan drivers and the system cannot determinate which is the correct one. The [solution](https://wiki.archlinux.org/title/Vulkan#Nvidia_-_vulkan_is_not_working_and_can_not_initialize) is to manually specify the ICD profile for Vulkan accourdinly with your card.

Since i have a hybrid laptop with a mux switch I cannot fix the ICD profile on a specific card, then i've developed this script that can change the ICD profile based on the currently active card.

This utility doens't replace [optirun/primusrun](https://www.bumblebee-project.org/) for OpenGL based applications.

## Depedencies

- [Vulkan](https://www.vulkan.org/) drivers (ICD profiles) for your cards
- [Bash](https://www.gnu.org/software/bash/)
- [glxinfo](https://dri.freedesktop.org/wiki/glxinfo)
- [curl](https://curl.se/) (only needed for automatic installation)
- [sudo](https://www.sudo.ws/) (only needed for automatic installation)


## Installation

You can install on your `/usr/local/bin` with this single line

```bash
curl -O https://raw.githubusercontent.com/h0m3/hybrid-utils/main/nvvk;sudo mv -v ./nvvk /usr/local/bin/nvvk;sudo chmod +x /usr/local/bin/nvvk
```

## Usage

Just add `nvvk` at the front of the Vulkan application you wanna run. eg. `nvvk steam`

## Forcing a GPU

You can force a specific GPU by passing `--nvidia` or `--amd` as an nvvk option, this will ignore the auto detection and force Vulkan drivers for that specific card.

This proven handy since the Vulkan autodetection tends to use an arbitrary card when both are present. You can force using your AMD or nvidia card. This should work even without [optimus](https://www.bumblebee-project.org/) installed, you only need both integrated and dedicated drivers and cards recognized.

You still need `glxinfo` installed.

## Using RADV instead of amdvlk

By default, if you have both amdvlk and radv (vulkan-radeon) installed, nvvk will prefer amdvlk, but if you want to use RADV anyway you can force it by setting `--radv` value

## Custom ICD files

You can set custom Vulkan ICD files using the default variable `VK_ICD_FILENAMES`, nvvk will still autodetect your card and use the correct driver but the ICD profiles set on `VK_ICD_FILENAMES` will take precedence over the system detected ones.

nvvk uses the filename to determinate the correct driver, here is a table with the filename and driver association. Make sure your custom driver has the correct name

filename | driver
-|-
`amd_icd32.json` | amdvlk 32 bits
`amd_icd64.json` | amdvlk 64 bits
`nvidia_icd.json` | nvidia proprietary
`radeon_icd.i686.json` | RADV / vulkan-radeon 32 bits
`radeon_icd.x86_64.json` | RADV / vulkan-radeon 64 bits

## DISABLE_LAYER_AMD_SWITCHABLE_GRAPHICS_1

`DISABLE_LAYER_AMD_SWITCHABLE_GRAPHICS_1` is always set to 1 to enforce the right driver trough `VK_ICD_FILENAMES`. If this option become a problem it will have a custom argument to disable it on future

## Intel driver

Im working to add Intel graphics support, for now only AMD and NVIDIA cards are supported

## nouveau driver

I dont know if nouveau has support to vulkan, and i dont need nouveau working so for now there wont be a nouveau support unless needed

## Software Vulkan, lavapipe

This falls in the same situation as nouveau, since i dont need this support right now i didn't added to the platform, but it may be a future addition
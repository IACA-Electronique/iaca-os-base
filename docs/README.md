# IACA-OS Recipe

## Step 0 : Raspbian base

This step describe how to install Raspbian base on Raspberry Pi.

IACA-OS can be based on each Raspbian release. At least one time by year, IACA Electronique choose one stable Raspbian release to base its OS.

Official base can be found here : https://repo.os.iaca-electronique.com/raspi-os/2025-12-04-raspios-trixie-arm64-lite.img.xz

**Download it**

This official Raspbian image is configured :
* SSH enabled
* User `iaca` with password `iaca`
* Three partitions structure (boot, rootfs, data)
* Custom bashrc

## Step 1 : Setup your environment

For IACA-OS build, we use a [IACA-BOX](https://iaca-electronique.com/iaca-box) board.

IACA-OS can also be built on any other Raspberry Pi board, but this tutorial is based on IACA-BOX.

Follow this step to flash the IACA-BOX board :
* [Flash IACA-BOX](https://docs.os.iaca-electronique.com/#/flashing/flash_from_scratch)

___

## Workflow

Follow these steps to build your own IACA-OS image :

1. [Configure swap](swap.md)
2. [Install IACA Layer](iaca-layer.md)
3. [Export to IACA image file](export.md)


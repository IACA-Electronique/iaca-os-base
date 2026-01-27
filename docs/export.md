# Export

In this tutorial, we'll use a system called [IACA Image](https://gitlab.iaca-electronique.com/linux/iaca-image-format-specifications) to manage our image release.

## Download the IACA Image Tool

* Download the extractor tool from [here](https://repo.os.iaca-electronique.com/os/tools/iaca-image-extractor.amd64-gnu)
* Download the config manager tool from [here](https://gitlab.iaca-electronique.com/linux/ifd-manager-cli/-/releases)

> The other builds are available [here](https://repo.os.iaca-electronique.com/os/tools/)

Officials repositories: 
* [https://gitlab.iaca-electronique.com/linux/iaca-image-extractor](https://gitlab.iaca-electronique.com/linux/iaca-image-extractor)
* [https://gitlab.iaca-electronique.com/linux/ifd-manager-cli](https://gitlab.iaca-electronique.com/linux/ifd-manager-cli)

## Usage

### 1. Connect your board to your computer

* If you use a Raspberry Pi, remove SD card from the Pi and plug it into your computer.
* If you use a IACA-BOX, see [this tutorial (part 1 & 2 only)](https://docs.os.iaca-electronique.com/#/flashing/flash_from_scratch?id=_1-prepare-the-host-computer).
* If you use a Compute Module-based board, see [this tutorial](https://github.com/raspberrypi/usbboot) to connect CM flash on your computer.

### 2. Extract the image

```bash
# Need root privileges
./iaca-image-extractor create --target <device> -f 20 --output <image>.iaca
```

* `<device>`: The device path of your SD card or Compute Module flash (e.g., `/dev/sdX` or `/dev/mmcblk0`)
* `<image>`: The name of the output image

### 3. Add image configuration

The IACA Image system supports multiple **configurations**, which define the image’s partition layout.
By default, the configuration uses a minimal structure to keep the image as small as possible.
However, if you use the extracted image as-is, much of the available space may go unused.
To prevent this, you can include additional configuration files in the image.

The `config` directory provides several example configuration files.
Since IACA-OS is typically installed on an IACA-BOX using Compute Module flash storage, this repository includes a configuration tailored for that board.

For this example, we'll use the [32GB configuration](../config/ifd_cm_32gb.json) of the CM.

```bash
# Need root privileges
./ifd-manager-cli --image <image>.iaca import 32GB config/ifd_cm_32gb.json
```

> This command can take a few minutes to complete.

You can check your configuration by running `ifd-manager-cli --image <image>.iaca list`.

### 4. 🥳 IACA-OS image is now ready to be [flashed](https://docs.os.iaca-electronique.com/#/flashing/flash_from_scratch)
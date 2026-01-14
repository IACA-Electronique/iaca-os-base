# Swap Configuration

Recent Raspberry Pi OS (formerly Raspbian) images have compatibility issues with swap when used with IACA-OS.
In 2025, Raspberry Pi OS introduced the [rpi-swap system](https://github.com/raspberrypi/rpi-swap).

This system is incompatible with the immutable structure of IACA-OS.

A solution was proposed in [this issue](https://github.com/raspberrypi/rpi-swap/issues/1), but it has not been merged yet.

## Manual Configuration

> **Note:** By default, IACA-OS disables swap. However, the issue is addressed here in case a user needs to enable or properly configure it.

### 1. Fix the Systemd Service

Edit the file `/usr/lib/systemd/system/rpi-setup-loop@.service` and ensure the `After` and `Wants` lines are present in the `[Unit]` section:

```ini
[Unit]
Description=rpi-setup-loop - set up file on loop device
After=local-fs.target
Wants=local-fs.target

[Service]
Type=oneshot
...
```

### 2. Disable Swap

To disable swap, edit `/etc/rpi/swap.conf`. Find the line `Mechanism=auto`, uncomment it if necessary, and change its value to `none`:

```bash
Mechanism=none
```

### 3. Reboot

Reboot your system for the changes to take effect. After rebooting, you can verify that swap is disabled by running:

```bash
swapon -s
```

If swap is successfully disabled, this command will return no output.
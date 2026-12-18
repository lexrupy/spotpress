# SpotPress

SpotPress is a presentation overlay for Linux with an X11 backend. It draws a fullscreen spotlight, laser pointer, pen, or magnifying glass, and can follow a presenter remote.

**Currently it only works on Linux with the X11 interface backend.**

## Features

- Spotlight, laser pointer, pen, and magnifying glass modes
- Multi-monitor support
- Preferences window and system tray icon
- Presenter remotes, with automatic mode switching
- Works with PyQt5 or PyQt6
- Command-line control through `spotpressctl` (IPC over `QLocalSocket`)

## Supported pointers

### Baseus Orange Dot Wireless Presenter

- ID `abc8:ca08` — _iTing BaseusPresent_

![Baseus Orange Dot Wireless Presenter](docs/baseus_orange_dot_ai.jpg)

### LeLong LE-7705

- ID `1915:1001` — _Nordic Semiconductor ASA Smart Control_

![LeLong LE-7705](docs/lelong_le7705.jpg)

### LeLong LE-7676

- ID `1915:1025` — _Nordic Semiconductor ASA USB Composite Device_

![LeLong LE-7676](docs/lelong_le7676.jpg)

## Dependencies

On Debian or Ubuntu, install PyQt6 when it is available:

```bash
sudo apt install pyqt6-dev pyqt6-dev-tools python3-pyudev python3-evdev python3-uinput
```

Or PyQt5:

```bash
sudo apt install pyqt5-dev pyqt5-dev-tools python3-pyudev python3-evdev python3-uinput
```

Some systems also need `libuinput-dev`.

To install the Python packages with pip instead:

```bash
pip install -r requirements.txt
```

## Running

```bash
python3 main.py
```

`spotpress.sh` does the same thing and uses `.venv/bin/python` when that interpreter exists.

The process stays in the background with a tray icon. From there you open preferences, choose devices, and switch overlay modes.

Debug logging:

```bash
python3 main.py --debug
```

Settings are stored in `~/.config/spotpress/config.ini` and edited from the preferences window.

## Command line

`spotpressctl` sends commands to the running instance:

```bash
spotpressctl --set-mode=spotlight
```

| Command | Description |
| --- | --- |
| `--start` | Starts SpotPress when it is not already running |
| `--show-window` | Opens the preferences window |
| `--hide-window` | Hides the preferences window |
| `--quit` | Quits SpotPress |
| `--set-mode=<MODE>` | `mouse`, `spotlight`, `laser`, `pen`, `mag_glass`, or `0`–`4` |
| `--set-auto-mode=on` | Enables automatic mode switching from the active device |
| `--set-auto-mode=off` | Disables automatic mode switching |

Mode numbers match the names in this order: `0` mouse, `1` spotlight, `2` laser, `3` pen, `4` mag_glass.

To put the controller on `PATH`:

```bash
sudo ln -s /path/to/spotpressctl.py /usr/local/bin/spotpressctl
```

## Permissions

SpotPress reads the presenter through hidraw or evdev and injects pointer and keyboard events through `/dev/uinput`. Without access to those devices it fails with:

```text
PermissionError: [Errno 13] Failed to open the uinput device
```

Load the kernel module if it is not already loaded (`lsmod | grep uinput` prints nothing):

```bash
sudo modprobe uinput
```

Load it on every boot by creating `/etc/modules-load.d/uinput.conf` with:

```text
uinput
```

`/dev/uinput` is often `root:root` mode `600`. A one-off `sudo chmod 666 /dev/uinput` works until the next reboot. To keep access, create `/etc/udev/rules.d/99-uinput.rules`:

```text
KERNEL=="uinput", MODE="0660", GROUP="input", OPTIONS+="static_node=uinput"
```

The presenter nodes need their own rules.

`/etc/udev/rules.d/99-baseus.rules`:

```text
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="abc8", ATTRS{idProduct}=="ca08", MODE="0666"
KERNEL=="hidraw*", ATTRS{idVendor}=="abc8", ATTRS{idProduct}=="ca08", MODE="0666"
SUBSYSTEM=="input", ATTRS{idVendor}=="abc8", ATTRS{idProduct}=="ca08", MODE="0666"
KERNEL=="event*", ATTRS{idVendor}=="abc8", ATTRS{idProduct}=="ca08", MODE="0666"
```

`/etc/udev/rules.d/99-lelong.rules`:

```text
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="1915", ATTRS{idProduct}=="1001", MODE="0666"
KERNEL=="hidraw*", ATTRS{idVendor}=="1915", ATTRS{idProduct}=="1001", MODE="0666"
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="1915", ATTRS{idProduct}=="1025", MODE="0666"
KERNEL=="hidraw*", ATTRS{idVendor}=="1915", ATTRS{idProduct}=="1025", MODE="0666"
```

Add your user to the `input` group, reload the rules, and log in again so the new group applies:

```bash
sudo usermod -aG input "$USER"
sudo udevadm control --reload-rules && sudo udevadm trigger
```

## Project structure

- `main.py` — application entry point
- `spotpressctl.py` — command-line controller
- `spotpress.sh` — launcher that prefers the local virtualenv
- `spotpress/` — core package
- `spotpress/spotlight.py` — fullscreen overlay
- `spotpress/ui/` — preferences, devices, and log tabs
- `spotpress/hw/lnx/` — Linux device monitors and presenter drivers
- `spotpress/qtcompat.py` — PyQt5 and PyQt6 compatibility layer
- `spotpress/ipc.py` — single instance and external commands

Device detection uses evdev and pyudev. IPC uses `QLocalServer` and `QLocalSocket`.

## License

SpotPress is licensed under the GNU Lesser General Public License, version 2.1. See `LICENSE`.

## Author

Alexandre da Silva (lexrupy)

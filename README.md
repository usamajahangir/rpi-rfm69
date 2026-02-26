# RFM69 Radio interface for the Raspberry Pi (lgpio compatible)

> **Fork of [jgillula/rpi-rfm69](https://github.com/jgillula/rpi-rfm69)** — adapted to use `rpi-lgpio` instead of the deprecated `RPi.GPIO`, with automatic support for old-style revision codes (Pi 1 / early Pi 2).

This package provides a Python wrapper of the [LowPowerLabs RFM69 library](https://github.com/LowPowerLab/RFM69) and is largely based on the work of [Eric Trombly](https://github.com/etrombly/RFM69) who ported the library from C.

## What's different from the original?

- **`rpi-lgpio`** replaces `RPi.GPIO` — works on Raspberry Pi OS Bookworm, Trixie, and Pi 5
- **Automatic old-style revision workaround** — Pi 1 Model B+, early Pi 2, and other boards with 4-digit revision codes work without manual `export RPI_LGPIO_REVISION=...`
- **Supports Pi 1 through Pi 5** — tested across all generations

## Installation

```bash
pip install rpi-rfm69-lgpio
```

Or from a fresh venv (recommended):

```bash
python3 -m venv ~/venv/rfm69
source ~/venv/rfm69/bin/activate
pip install rpi-rfm69-lgpio
```

If you previously had `RPi.GPIO` installed, remove it first:

```bash
pip uninstall RPi.GPIO -y
pip install rpi-rfm69-lgpio
```

## Quick Start

```python
from RFM69 import Radio, FREQ_433MHZ

with Radio(FREQ_433MHZ, node_id=1, network_id=100, isHighPower=True) as radio:
    radio.send(2, "Hello!", attempts=3)
    
    packet = radio.get_packet(timeout=5)
    if packet:
        print(packet)
```

## Wiring & Documentation

For details on how to connect an RFM69 module and the full API, check out the [documentation](https://rpi-rfm69.readthedocs.io/).

## Original Project

This is a fork of [jgillula/rpi-rfm69](https://github.com/jgillula/rpi-rfm69). All credit for the original library goes to Jeremy Gillula and contributors.

## License

GPL v3
# EcoNet Ethernet Adaptor

A wired, local-only replacement for the Rheem EcoNet Wi-Fi module. An ESP32 Ethernet board talks
to the appliance over its RS485 port and exposes everything to
[Home Assistant](https://www.home-assistant.io/) through [ESPHome](https://esphome.io/).

- **Wired Ethernet**: no Wi-Fi, no open fallback hotspot next to the appliance.
- **Local control**: no cloud, keeps working when the internet is down, and responds
  noticeably faster than the stock EcoNet Wi-Fi module.
- **Encrypted**: the Home Assistant API and over-the-air updates share one encryption key.
- **Built-in web page**: view and control everything, and watch the live log, from any
  browser, with or without Home Assistant.
- **Debug on demand**: switch on detailed logging and a raw RS485 trace at runtime, with no reflash.

All the protocol work is done by the excellent
**[esphome-econet](https://github.com/esphome-econet/esphome-econet)** project. This repository
adds an Ethernet hardware build, a parts list, wiring and a tested configuration for it.

> **Tested on:** Rheem XE50T10HD50U0 (50 gal heat pump water heater) with ESPHome 2026.11.2
> and esphome-econet v3.8.7. Other EcoNet appliances supported by esphome-econet should work
> by changing one line of the config (see [Configuration](#configuration)).

---

## Parts list

| Qty | Part | Notes |
|---|---|---|
| 1 | **WT32-ETH01** (ESP32 + LAN8720 Ethernet) | Any revision. Powered from 5 V. |
| 1 | **MAX13487E TTL-to-RS485 module**, auto direction (e.g. QCCAN) | 5 V. Fail-safe receiver, no DE/RE pin. See [why this chip](#why-a-max13487e-and-not-a-max485). |
| 1 | **1 kΩ resistor**, 1/4 W | Voltage divider, series leg |
| 1 | **2 kΩ resistor**, 1/4 W | Voltage divider, leg to GND |
| 1 | **5 V DC power supply**, 1 A or more | The WT32-ETH01 draws ~250 mA peaks with Ethernet up. |
| 1 | **RJ12 (6P6C) cable** + **RJ12 screw-terminal breakout** | Plugs into the appliance's EcoNet port. |
| 1 | **Ethernet cable** | To your switch or router |
| 1 | **USB-to-TTL serial adapter, 3.3 V** (FTDI FT232R or similar) | First flash only. Later updates go over the network. |
| — | Breadboard or perfboard, jumper wires | Solder or use screw terminals for a permanent install. |
| — | Enclosure (optional) | Keep it away from condensate and water lines. |

---

## Wiring diagram

[![Wiring diagram: WT32-ETH01 to MAX13487 module to Rheem EcoNet port](wiring-diagram.png)](wiring-diagram.png)

Click the image for full size. The source is [`wiring-diagram.svg`](wiring-diagram.svg). A text
version follows:

```
                ┌────────────────────┐                     ┌────────────────────┐
  +5V supply ───┤ 5V                 │                     │                5V0 ├─── +5V supply
  GND ──────────┤ GND                │                     │                GND ├─── GND
                │                    │                     │                    │
                │     WT32-ETH01     │                     │  MAX13487E module  │
                │                    │                     │                    │
                │          IO14 (TX) ├─────────────────────┤ RXD                │
                │                    │                     │                    │
                │          CFG  (RX) ├──────┬───[ 1 kΩ ]───┤ TXD                │
                │                    │      │              │                    │
                │ 485_EN: not used   │  [ 2 kΩ ]           │   A+    B−    GND  │
                │ RJ45 ──► your LAN  │      │              └────┬─────┬─────┬───┘
                └────────────────────┘     GND                  │     │     │
                                                           ┌────┴─────┴─────┴───┐
                                                           │ pin 3 pin 4 pin 5  │
                                                           │   RJ12 breakout    │
                                                           └─────────┬──────────┘
                                                                     │ RJ12 cable
                                                                     ▼
                                                           appliance EcoNet port

  All grounds are common: supply GND, WT32 GND, module GND (both), RJ12 pin 5.
```

### Connection tables

**Power**

| From | To |
|---|---|
| 5 V supply **+5V** | WT32 **5V**, module **5V0** |
| 5 V supply **GND** | WT32 **GND**, module **GND** |

**WT32-ETH01 ↔ MAX13487E module**

| WT32 pin | Module pin | Notes |
|---|---|---|
| **IO14** (GPIO14, UART TX) | **RXD** | Direct |
| **CFG** (GPIO32, UART RX) | **TXD** | Through the voltage divider below |
| **485_EN** (GPIO33) | — | Not connected. The MAX13487E sets the direction itself. |

**Voltage divider (module TXD → WT32 CFG)**

The module runs at 5 V, so its TXD output swings to 5 V, but the ESP32's pins are 3.3 V.
The divider brings it down to about 3.3 V:

```
module TXD ──[ 1 kΩ ]──┬── WT32 CFG (GPIO32)
                       │
                    [ 2 kΩ ]
                       │
                      GND
```

With the module powered and the bus idle, CFG should measure **about 3.0–3.4 V** to GND.
Below ~2.6 V, use 680 Ω instead of 1 kΩ for the top resistor. Above 3.6 V, the two resistors
are probably swapped.

**Appliance side (RJ12)**

| RJ12 pin | Module terminal |
|---|---|
| **3** | **A+** |
| **4** | **B−** |
| **5** | **GND** |
| 1, 2, 6 | Leave unconnected |

RJ12 pins are counted with the gold contacts facing you and the cable pointing down: pin 1 is
on the left. Screw-terminal breakouts often number their terminals in reverse, so confirm with
a continuity (beep) test from the terminal to the plug contact before you plug it in.

> **A/B labels are not consistent between modules.** If the log shows bytes arriving but
> *"no valid EcoNet frames"*, swap the A+ and B− wires. It does no harm to try both ways.

---

## Configuration

The config is in [`config/econet-ethernet.yaml`](config/econet-ethernet.yaml). It pulls in the
esphome-econet package and removes everything Wi-Fi related.

1. **Install ESPHome** ([instructions](https://esphome.io/guides/installing_esphome)), either
   as the Home Assistant add-on or on the command line (`pip install esphome`).
2. **Create your secrets file:**
   ```bash
   cd config
   cp secrets.yaml.example secrets.yaml
   openssl rand -base64 32      # paste the output as api_encryption_key
   ```
   Also set `web_username` and `web_password` for the device's web page.
3. **Choose your appliance package.** In the `packages:` section, set `file:` to the one that
   matches your appliance:

   | Appliance | `file:` |
   |---|---|
   | Heat pump / hybrid water heater | `econet_heatpump_water_heater.yaml` |
   | Electric tank water heater | `econet_electric_tank_water_heater.yaml` |
   | Tankless water heater | `econet_tankless_water_heater.yaml` |
   | HVAC | `econet_hvac_*.yaml`, see [esphome-econet](https://github.com/esphome-econet/esphome-econet) |

4. **Validate:** `esphome config econet-ethernet.yaml` should end with
   *"Configuration is valid!"*. A warning that **GPIO0 is a strapping pin** is expected on the
   WT32-ETH01, because GPIO0 is the Ethernet clock input.

---

## First flash (serial)

The WT32-ETH01 has no USB port, so the first flash goes through a 3.3 V USB-to-TTL adapter.

| USB-TTL adapter | WT32-ETH01 |
|---|---|
| TX | **RXD** (RX0, GPIO3) |
| RX | **TXD** (TX0, GPIO1) |
| GND | **GND** |

- Use the pins labeled **TXD/RXD**, not TXD2/RXD2.
- Power the board from the 5 V supply rather than the adapter's 3.3 V pin, which often can't
  supply enough current.

1. Connect **IO0 to GND**, then power the board up. It only enters flash mode if IO0 is
   grounded at power-up.
2. Run `esphome run econet-ethernet.yaml` and choose the serial port.
3. When it finishes, **remove the IO0-to-GND jumper.** IO0 is also the Ethernet clock, so
   Ethernet won't work while it's grounded. Plug in Ethernet and power-cycle the board.

After this, updates go over the network: `esphome run econet-ethernet.yaml --device <board-ip>`.

---

## Web page

The device serves its own web page at `http://<device-ip>/`. Log in with `web_username` /
`web_password` from your `secrets.yaml`. It shows every sensor and control, plus the live
device log, and works with no internet connection because the page's files are built into
the firmware.

Memory is not a concern: with the web page and debug options, the firmware uses about
**32% of flash and 18% of RAM** on the WT32-ETH01.

## Debug and trace logging

Two controls appear under the device's **Configuration** section in Home Assistant and on
the web page:

| Control | What it does |
|---|---|
| **Log Level** (select) | Changes the log level at runtime: NONE, ERROR, WARN, INFO, CONFIG, DEBUG, VERBOSE. The device boots at DEBUG. |
| **RS485 Trace** (switch) | Hex-dumps every byte sent (`>>>`) and received (`<<<`) on the RS485 bus, and raises the log level to VERBOSE. Turning it off returns to DEBUG. Always off after a reboot. |

To see the output, open the web page's log panel, the ESPHome dashboard's **Logs**, or run
`esphome logs econet-ethernet.yaml`. Example trace lines:

```
[D][uart_debug]: >>> 80:00:10:00:00:80:00:03:40:00:34:00:00:1E:02:01:...
[D][uart_debug]: <<< 80:00:00:F1:00:80:00:10:00:00:06:00:01:1F:09:01:...
```

The trace is very chatty, so turn it off when you're done. It's the quickest way to answer
"is the appliance talking at all?" when filing an issue with esphome-econet.

---

## Adding to Home Assistant

Home Assistant usually discovers the device on its own (**Settings → Devices & services**).
If it doesn't, add the **ESPHome** integration manually with the board's IP address, port
**6053**. When asked, enter the `api_encryption_key` from your `secrets.yaml`.

**Tip:** reserve a fixed IP for the board's MAC address in your router's DHCP settings.

---

## Troubleshooting

Read the device log on the web page, or with `esphome logs econet-ethernet.yaml` (over the
network or serial). The esphome-econet component prints helpful diagnostics. For more detail,
turn on [RS485 Trace](#debug-and-trace-logging).

| Symptom | Likely cause |
|---|---|
| *"Saw own TX echo (UART pins and RS485 transceiver look OK) … no valid EcoNet frames"* | Serial wiring is fine. **Swap A and B**, then check that RJ12 pin 5 (GND) is connected. |
| *"Received N RX bytes … but no valid EcoNet frames"* | Same as above: A/B reversed, GND missing, or a weak RS485 signal (see the MAX485 section below). |
| No TX echo, no RX bytes at all | IO14/CFG wiring. Try swapping the wires on the module's RXD and TXD. Measure the CFG voltage. |
| **Microcontroller Connected** stays off | The appliance isn't answering. Check everything above, and that the RJ12 plug is fully seated. |
| Board drops off the network "randomly" | Power. Check the supply rating and loose jumpers, and **make sure the outlet isn't on a light switch.** (This really happened.) |
| Ethernet lights on but the board never boots | IO0 still grounded from flashing, or a power supply that sags. |
| Log warns `... : UNSUPPORTED` for some datapoints | Normal: your appliance model doesn't report those values. |

### Why a MAX13487E and not a MAX485?

The common blue **MAX485 module** has a **120 Ω termination resistor** across A and B
but only **20 kΩ bias resistors**. On this bus that left about **3–15 mV** between A and B
when the bus was idle. A standard RS485 receiver needs about **200 mV** to read reliably,
so frames arrived corrupted and it only worked some of the time.

Fixes, best first:

1. **Use a module with a "true fail-safe" receiver**, such as the **MAX13487E/MAX13488E**
   (auto direction) or TI **SN65HVD7x / THVD14xx**. Those read a solid idle "1" even with
   0 V between A and B. This is the build documented here.
2. With a MAX485 module: add **1 kΩ bias resistors** (A to 5 V, B to GND), or remove the
   120 Ω termination resistor (often marked "121"). Also set
   `econet: flow_control_pin: GPIO33` and wire 485_EN to the module's DE and RE pins,
   tied together.

---

## Credits and related projects

- **[esphome-econet](https://github.com/esphome-econet/esphome-econet)**: the EcoNet protocol
  implementation and appliance packages this build relies on. Full credit to its authors and
  contributors. For supported appliances and protocol details, start there.
- **[ESPHome](https://esphome.io/)** ([GitHub](https://github.com/esphome/esphome)): the
  firmware framework.
- **[Home Assistant](https://www.home-assistant.io/)**: the home automation platform.

## License

[MIT](LICENSE): free to use, modify and share. ESPHome and esphome-econet are separate projects
under their own licenses (see [NOTICE](NOTICE)).

Rheem and EcoNet are trademarks of their respective owners. This project is not affiliated
with or endorsed by Rheem. Working on an appliance's control port is at your own risk.

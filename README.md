# esphome-r503-garage

Fingerprint garage door opener with a **GROW R503** capacitive fingerprint sensor, a
**LOLIN S2 Mini** (ESP32-S2), **ESPHome**, **Home Assistant** and a **Shelly 1 Mini**
that triggers the garage door drive.

A recognised finger fires an event in Home Assistant, which then triggers the garage
door drive via a **Shelly 1 Mini** installed directly at the drive. Fingers are enrolled,
named and deleted from a Home Assistant dashboard – no need to touch the ESP again.

## Overall setup

```
 outside (flush-mounted box)            Home Assistant              inside (garage)
┌──────────────────────────┐   WiFi   ┌────────────────┐   WiFi   ┌────────────────────┐
│ R503 ── LOLIN S2 Mini     │ ───────► │ event matched  │ ───────► │ Shelly 1 Mini      │
│ (ESPHome)  + 5 V supply   │  (API,   │ → confidence ✓ │          │ dry contact ──► key│
└──────────────────────────┘ encrypted)│ → pulse relay  │          │ switch input drive │
                                       └────────────────┘          └────────────────────┘
```

- The ESP never switches the door itself. It only reports the match to Home Assistant.
- Home Assistant checks the confidence and briefly closes the relay of a **Shelly 1 Mini**.
- The Shelly's potential-free contact is wired in parallel to the **key switch input**
  (Schlüsselkontakt) of the garage door drive and sits directly at the drive – on the
  protected side. Opening the outside box gives no direct access to the door.

## Overall setup

```
 outside                          |  garage drive                 |  network
 ---------------------------------+-------------------------------+--------------------
 R503 sensor + LOLIN S2 Mini      |  Shelly 1 Mini                |  Home Assistant
 (flush-mounted box, IP44 cover)  |  relay contact parallel to    |
        |                         |  the key switch input         |
        |  "finger matched"       |        ^                      |
        +-------- WiFi (ESPHome API) --------> HA automation ------+
                                  |        |  short pulse         |
                                  |        +-- WiFi --------------+
```

1. A finger is placed on the R503; the sensor matches it internally.
2. The ESP32-S2 sends the event `esphome.fingerprint_matched` (finger ID, confidence) to
   Home Assistant.
3. If the confidence is high enough, Home Assistant switches a **Shelly 1 Mini** over WiFi.
4. The Shelly's relay contact is wired in parallel to the **key switch contact**
   (Schlüsselschalter input) of the garage door drive and closes it briefly – exactly like
   turning the key. The drive opens the door.

The device that actually triggers the drive therefore sits inside the garage; the box
outside only contains the sensor, the ESP and its power supply.

## Features

- Fingerprint matching on the R503 itself; ESPHome sends `esphome.fingerprint_matched`
  (finger ID + confidence) and `esphome.fingerprint_unmatched` events to Home Assistant.
- RGB ring LED feedback: blue = scanning, green = match, red flashing = no match,
  blue breathing = enrolling.
- Home Assistant package:
  - enroll / delete fingers from the dashboard (slot, name, number of scans)
  - name registry for 10 slots, editable directly on the dashboard
  - consistency check between sensor and registry (unnamed slots, orphaned names)
  - garage door opens only above a configurable minimum confidence
  - notification with the recognised person's name
- Dashboard card with confirmation dialog before deleting.
- "Delete all" exists as a service only – deliberately not on the dashboard.

## Repository content

| File | Purpose |
|---|---|
| [`esphome/fingerprintsensorgarage.yaml`](esphome/fingerprintsensorgarage.yaml) | ESPHome device configuration |
| [`esphome/secrets.yaml.example`](esphome/secrets.yaml.example) | Template for your `secrets.yaml` (placeholders only) |
| [`homeassistant/packages/fingerprint.yaml`](homeassistant/packages/fingerprint.yaml) | Home Assistant package (helpers, scripts, automations, template sensors) |
| [`homeassistant/dashboard/fingerprint_card.yaml`](homeassistant/dashboard/fingerprint_card.yaml) | Dashboard card |

All credentials are placeholders (`<WIFI_SSID>`, `<WIFI_PASSWORD>`, …) and are read
from `secrets.yaml`, which is excluded via `.gitignore`.

## Hardware

| Part | Notes |
|---|---|
| GROW R503 | capacitive fingerprint sensor with RGB ring LED, UART, 3.3 V; fits a ~25 mm bore |
| LOLIN S2 Mini | ESP32-S2, native USB-C |
| Power supply | Mean Well IRM-03-5 or IRM-05-5 (230 V AC → 5 V DC) – see below |
| Connectors | e.g. Wago 221 lever connectors for the mains side and the PCB-pin outputs |
| Electrolytic capacitor (optional) | 100–220 µF / ≥ 10 V across the 5 V input of the S2 Mini |
| Shelly 1 Mini | WiFi relay in the garage, relay contact wired to the key switch input of the garage door drive |
| Shelly 1 Mini | at the garage door drive; potential-free relay contact to the drive's key switch input |
| Flush-mounted box | standard German flush-mounted box (Unterputzdose) |
| Cover frame | Gira 021167, frame 1-gang, Gira TX_44 |
| Blank cover | Gira 026867, blank cover TX_44, IP44, anthracite – with a hole drilled to the sensor's diameter |

## Mounting

Everything (R503, LOLIN S2 Mini, power supply) is built into a standard flush-mounted
box. It is closed with a Gira TX_44 frame (021167) and an IP44 blank cover (026867).
A hole with the diameter of the R503 is drilled into the blank cover; the sensor is
inserted from behind so that only the sensor surface with the LED ring is visible.

## Wiring

### R503 → LOLIN S2 Mini

The wire colours of the R503 vary between batches. **The pin order on the connector is
what counts**, not the colour. Colours below are those of the author's sensor.

| R503 pin | Function | Wire colour (example) | LOLIN S2 Mini |
|---|---|---|---|
| 1 | V+ 3.3 V | red | 3V3 |
| 2 | GND | black | GND |
| 3 | TXD (sensor → ESP) | yellow | GPIO16 (RX) |
| 4 | RXD (sensor ← ESP) | brown | GPIO18 (TX) |
| 5 | Wakeup / touch out (active LOW) | blue | GPIO33 |
| 6 | 3V3_TOUCH (touch ring supply) | white | 3V3 (together with red) |

TX/RX are crossed. Everything runs at 3.3 V – no level shifter needed. Both supply
wires (red and white) can share the single 3V3 pin of the S2 Mini.

Keep the UART cable between sensor and ESP short; at 57600 baud long runs can cause
transmission errors.

### Power supply → LOLIN S2 Mini (via the 5 V pin)

| Power supply | Connection |
|---|---|
| AC L / N | mains (230 V), with fuse |
| +Vo (5 V) | S2 Mini **5V** (VBUS) pin |
| −Vo | S2 Mini **GND** |

Optionally solder an electrolytic capacitor (100–220 µF) between 5V and GND directly at
the board to buffer transients. Never connect USB and the mains supply at the same
time – disconnect mains before flashing via USB.

> ⚠️ This involves 230 V mains wiring. Only build it if you are qualified to do so,
> use a fuse and keep sufficient clearance between mains and low-voltage parts.

### Shelly 1 Mini → garage door drive

| Shelly 1 Mini | Connection |
|---|---|
| Relay contact | in parallel to the key switch contacts (Schlüsselschalter / external push-button input) of the garage door drive |
| Power supply | according to the Shelly manual (mains or the drive's supply, depending on the variant) |

Configure the relay as a **short pulse** (e.g. auto-off after 0.5–1 s in the Shelly
settings), so the contact behaves like a briefly turned key. Check in the drive's manual
which input to use and that it expects a potential-free contact.

In Home Assistant the Shelly appears as a switch (`switch.<shelly_garage>`). The package
opens the door via `cover.garage_door`; if you have no cover entity, replace that action
in `fp_open_garage` with a pulse on the Shelly:

```yaml
      - action: switch.turn_on
        target:
          entity_id: switch.<shelly_garage>   # auto-off configured in the Shelly
```

### ⚠️ Use a good-quality power supply – not the HLK-PM01

The first build used a cheap **HLK-PM01** module. The sensor then worked reliably for one
person but not at all for another, and it worked from a power bank but not from mains.
The blue LED did not even light up – the capacitive touch detection (wakeup on GPIO33)
did not trigger.

Cause: the HLK-PM01 has poor galvanic isolation and a high capacitive leakage current
between primary and secondary side. The secondary ground "floats" relative to earth,
which undermines the body-capacitance reference the R503's capacitive touch ring relies
on. Whether a finger is detected then depends on the person.

Fix: a properly certified supply such as the **Mean Well IRM-03-5 / IRM-05-5** (small
enough for a flush-mounted box). With it, detection works reliably for everyone.

## Installation

### 1. Flash the ESP32-S2

1. Copy the entries from `esphome/secrets.yaml.example` into your ESPHome `secrets.yaml`
   and fill in your own values.
2. Create the device in the ESPHome dashboard and paste
   `esphome/fingerprintsensorgarage.yaml`.
3. First flash via USB. Notes for the S2 Mini (native USB):
   - Bootloader mode: hold button **0** while plugging in USB (or hold 0, tap RST,
     release 0).
   - Windows: if the board is not recognised, assign the driver manually in Device
     Manager → *Microsoft → USB Serial Device* (uncheck "show compatible hardware").
   - If the browser flasher fails, download the factory image and flash with esptool:
     ```
     py -m esptool --chip esp32s2 --port <COM_PORT> read-mac
     py -m esptool --chip esp32s2 --port <COM_PORT> --baud 460800 write-flash 0x0 fingerprintsensorgarage.factory.bin
     ```
4. Later updates go over the air (OTA).

The log should show sensor status 4 (ready).

### 2. Shelly 1 Mini at the garage door drive

1. Connect the Shelly's potential-free relay contact (I / O) in parallel to the key
   switch (Schlüsselkontakt / impulse) input of the drive – see the drive's manual for
   the terminals. Power the Shelly according to its manual.
2. In the Shelly settings set **Auto off** to about 0.5–1 s, so that each switch-on
   produces a short pulse like a key switch.
3. Add the Shelly to Home Assistant. Expose it as `cover.garage_door` (e.g. via a
   template cover whose `open_cover` action switches the Shelly relay on), or change the
   action in `fp_open_garage` to `switch.turn_on` of the Shelly relay.

### 3. Home Assistant

1. Add the device to Home Assistant (ESPHome integration) and allow it to perform
   Home Assistant actions (device options → *Allow the device to perform Home Assistant
   actions*), so that it may fire events.
2. Copy `homeassistant/packages/fingerprint.yaml` into your packages folder and include
   it in `configuration.yaml`:
   ```yaml
   homeassistant:
     packages:
       fingerprint: !include integrations/fingerprint.yaml
   ```
3. Replace `cover.garage_door` with the entity of your garage door (see step 2).
4. Restart Home Assistant.
5. Add the dashboard card from `homeassistant/dashboard/fingerprint_card.yaml`
   (requires `vertical-stack-in-card` and `card-mod` from HACS).

The package uses the entity IDs generated from the ESPHome device name
`fingerprintsensorgarage` (e.g. `sensor.fingerprintsensorgarage_gespeicherte_finger`).
If you rename the device, adapt the package and the card.

## Usage

- **Enroll:** set slot, enter a name, press *Anlernen*, place the finger when the LED
  breathes blue (as often as set in *Anzahl Scans*). The name is stored automatically.
- **Rename:** edit the slot name fields directly.
- **Delete:** set slot, press *Löschen*, confirm.
- Enrolled templates are stored in the R503's own flash. They survive power loss,
  reflashing the ESP and firmware updates; only the delete services remove them.
  The R503 holds up to 200 templates (`Sensor Kapazität` shows the actual value).

## Security notes

- The door drive is only triggered by the Shelly at the drive, controlled by Home
  Assistant – there is no wire from the outside box to the drive.
- The R503 reports "match" unencrypted over UART, but the door is only opened by Home
  Assistant (via the Shelly inside the garage) after an authenticated (encrypted API)
  event from the ESP. Nothing in the outside box can trigger the drive directly. Keep the box
  closed and screwed – with the flush-mounted IP44 cover only the sensor surface is
  accessible. Where possible, place the ESP and power supply on the protected side.
- Set a **sensor password** (see comments in the ESPHome YAML). Without it, someone could
  replace the sensor with their own and enroll their own finger.
- The minimum confidence in `fp_open_garage` is 50; 60–70 is stricter for a door opener.
- Keep a fallback way to open the door (key, Home Assistant) in case sensor or WiFi fail.

## License

GPL-3.0, see [LICENSE](LICENSE).

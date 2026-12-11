# Flutlicht – tide clock moon lamp

Software for **Flutlicht**, a 3D printed lamp that shows the tide of your coast and the moon above it.
The printable files, photos and the build instructions are on MakerWorld:

**https://makerworld.com/models/3789210**

## What the lamp shows

- The real water level of your gauge, as a column of light between low water and high water
- The real moon phase, stepless from new moon to full moon
- The sea state, following wind and gusts from your weather forecast
- A dot of light that travels up to the moon while the tide comes in, and down while it runs out
- The hours until the next high or low water, in the illuminated lettering
- Storm surges: the water climbs above the high water mark and the lettering pulses red

Six demo programs are built in (tides in time lapse, moon phases, spring tide and neap tide,
sea state, storm surge), so the lamp also runs without any data.

## Files

| File | What it is |
|---|---|
| `flutlicht.yaml` | Complete ESPHome configuration for the ESP32 |
| `flutlicht_homeassistant.yaml` | Home Assistant package: feeds the lamp with water level, moon phase, sea state and tide times |

## Hardware

- ESP32 dev board
- 66 WS2812 LEDs: moon 24, water 36 (3 rows of 12), lettering 6
- Data pins, each through a 220 Ω resistor: moon `GPIO5`, water `GPIO21`, lettering `GPIO19`.
  You can change them at the top of `flutlicht.yaml` under `substitutions`
- 5 V / 3 A USB-C power supply

## Setup

1. **ESPHome:** create a new device, replace its configuration with `flutlicht.yaml`,
   put `wifi_ssid` and `wifi_password` into your `secrets.yaml` and install it on the ESP32.
   Home Assistant then finds the lamp by itself.
2. **Gauge:** add a water level sensor for your coast to Home Assistant.
   In Germany the built-in PEGELONLINE integration works well. Any sensor that reports
   the level in centimetres will do.
3. **Package:** copy `flutlicht_homeassistant.yaml` into your `packages` folder,
   replace `sensor.my_gauge_water_level` with your sensor and enter the mean low water and
   mean high water of your gauge in the two lines marked `<-- EDIT`. Restart Home Assistant.

After that, set the lamp's **Program** to **Live**.

## Good to know

- With three LED strips on one ESP32 the `rmt_symbols` values in the configuration matter.
  Leave them as they are.
- The moon is limited in brightness on purpose, so the printed parts stay cool.
- Written for ESPHome 2026.11 and an ESP32 dev board (esp-idf framework).

## License

The files in this repository are free to use and adapt for your own lamp.
The 3D model itself is published on MakerWorld only, under the license stated there.

---

Deutsch: Software zur Gezeitenlampe Flutlicht. Druckdateien und Anleitung (auch auf Deutsch) gibt es bei MakerWorld, Link oben.

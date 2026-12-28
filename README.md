# ebusd-wolf-cgg2

ebusd configuration for the **Wolf CGG-2** gas boiler (non-condensing) with **Wolf BM** control module, developed through live eBUS reverse engineering.

This repository provides a complete, ready-to-use stack including MQTT auto-discovery for Home Assistant.

> **⚠️ Disclaimer:** This configuration is provided as-is, based on findings from a single CGG-2-18 installation. Use at your own risk. Incorrect parameter settings may affect boiler operation. Always verify critical parameters against your device documentation before writing — especially:
> - **HG21** (min. boiler temperature): The Wolf manual requires more than 40 °C to prevent damage to the appliance (factory setting: 40 °C). The BM display offers 20–90 °C, but on this unit values below 40 °C jump back to 40 °C and values above 60 °C jump back to 60 °C.
> - **HG22** (max. boiler temperature): Observe manufacturer limits.
> - **HG23** (DHW max. temperature): Risk of scalding. The Wolf manual allows 60–80 °C (factory setting: 65 °C) and requires suitable scald protection.

---

## Tested with

- Wolf CGG-2-18 (burner control, eBUS slave 0x08)
- Wolf BM control module, first generation (Master=0x30, Slave=0x35, SW=0204)
- Wolf radio receiver for wireless outdoor sensor and remote control (Art. 27 44 209, with DCF77 clock), eBUS master 0x0f
- ebusd v26.1 (Home Assistant app 26.1.11)
- Home Assistant 2026.12.3 with MQTT (Mosquitto) integration

The second byte of the identification tells the two module generations apart: 0x18 is a BM, 0x20 a BM-2 (Wolf device list in [ism7mqtt](https://github.com/zivillian/ism7mqtt)). The registers described here were tested on a BM only.

---

## Bus Layout

```
QQ=03 / ZZ=08  — burner control (Feuerungsautomat) of the CGG-2
QQ=30 / ZZ=35  — BM control module (also answers at 0c, 15, 75 and f6 with identical data)
QQ=0f          — Wolf radio receiver (0700 broadcast with outdoor temperature); its slave address 14 does not answer
QQ=f1          — another sender address of the BM; sends the 0503 and 0800 broadcasts
```

QQ=f1 identifies itself like the BM (manufacturer 0x50, SW 0204), and f6 is the slave address that belongs to it. This is not a complete list; further addresses are visible on the bus.

A tado° (or any other room thermostat) in relay mode is not an eBUS device: it is a potential-free contact on input E1 of the boiler (HG13 = 1).

Identification (`hex -n <ZZ> 0704`):

```
08: manufacturer 0x40, ID 01 1d 00 40 01, SW ffff
35: manufacturer 0x50, ID 01 18 00 00 00, SW 0204
```

ebusd shows 0x40 as "ENCON" and 0x50 as "Kromschroeder". These names come from the manufacturer list in `broadcast.csv` and ebusd; they say nothing about who actually built the device.

---

## Files

| File | Description |
|---|---|
| `15.csv` | Main config: operating data, HG parameters, error history, BM operating mode |
| `_templates.csv` | Field type templates (standard Wolf/Kromschröder) |
| `broadcast.csv` | Broadcast messages: date/time, outdoor temperature, boiler data (0503) |
| `mqtt-hassio.cfg` | MQTT auto-discovery for Home Assistant |
| `CHANGELOG.md` | List of changes |

Message names and field comments in the CSV files are German, following the terms used by Wolf.

---

## Installation

Place the three CSV files and `mqtt-hassio.cfg` in your ebusd configuration directory. With the ebusd Home Assistant app, this is `/app_configs/<app_id>/` (formerly `/addon_configs/`), mapped to `/config/` inside the container.

```
/config/
├── 15.csv
├── _templates.csv
├── broadcast.csv
└── mqtt-hassio.cfg
```

ebusd options:

```
--configpath=/config
--mqttjson
--mqttint=/config/mqtt-hassio.cfg
--enablehex
```

`--enablehex` is only needed for the `hex` commands shown below. Without it ebusd answers `ERR: command not enabled`.

> **Important:** Do **not** use `--scanconfig` with this layout. ebusd then looks for the file in a subfolder named after the manufacturer. The burner control (ZZ=08) identifies with manufacturer 0x40, so ebusd searches a folder `encon` and finds nothing. With `--configpath` alone, all files are loaded directly.

The name `15.csv` follows the ebusd convention (file name = slave address; the BM also answers at 0x15). With `--configpath` alone, the name has no function.

In the examples below, `172.30.33.1 8888` is the address of the ebusd app inside Home Assistant on this installation. Adjust host and port to yours.

---

## Operating Data

All registers: ZZ=08, PBSB=5022.

| Name | Circuit | ID | TelegramNr | Description |
|---|---|---|---|---|
| `temp_burner` | `betrd_bm` | cc0d00 | 13 | Boiler temperature °C (same register as `vorlauf_ist`) |
| `performance_burner` | `betrd_bm` | cc6f01 | 367 | Burner modulation % |
| `no_of_firing` | `betrd_bm` | cc2602 | 550 | Burner starts, lower word (same register as `hg91`) |
| `op_hrs_heating` | `betrd_bm` | cc2a02 | 554 | Burner operating hours (same register as `hg90`) |
| `op_hrs_supply` | `betrd_bm` | cc2802 | 552 | Mains-on hours, lower word (same register as `hg9x`) |
| `vorlauf_soll` | `feuerung` | b80200 | 2 | Flow setpoint °C |
| `vorlauf_ist` | `feuerung` | 280d00 | 13 | Flow actual °C |
| `warmwasser_soll` | `feuerung` | e40300 | 3 | DHW setpoint °C (10 °C = DHW not released) |
| `warmwasser_ist` | `feuerung` | cc0e00 | 14 | DHW actual °C |
| `pwm_pumpe` | `feuerung` | 6d6d01 | 365 | Pump speed % |
| `tn914_luefter_hg` | `feuerung` | fb9203 | 914 | Exhaust fan speed rpm |
| `tn374_hgstatus` | `feuerung` | 617601 | 374 | Boiler status, see below |
| `tn370_bits_hg` | `feuerung` | 4d7201 | 370 | Inputs, bit field, see below |
| `tn371_bits` | `feuerung` | 117301 | 371 | Outputs, bit field, see below |

**Burner starts and mains-on hours are 32-bit counters.** The registers above hold only the lower 16 bits and restart at 0 after 65535. The upper words are `tn551_high_word` and `tn553_high_word`:

```
burner starts  = tn551_high_word * 65536 + hg91
mains-on hours = tn553_high_word * 65536 + hg9x
```

The upper word is not polled by default: it changes only once per 65536 counts. Read it with `read -f`.

**Boiler status (`tn374_hgstatus`)** — values observed on this unit: 0 standby, 2 burner on for heating, 3 heat demand, 5 lockout time with heat demand, 6 overrun after heating, 15 DHW cylinder charging, 17 overrun after DHW charging.

**Bit fields** (bits counted from 0; names from the Wolf parameter list in ism7mqtt):

| Bit | `tn370_bits_hg` (inputs) | `tn371_bits` (outputs) |
|---|---|---|
| 1 | | gas valve 1 |
| 2 | | gas valve 2 |
| 3 | flame | exhaust fan |
| 4 | input E1 | pump |
| 5 | safety temperature limiter (STB) | 3-way valve (DHW) |
| 6 | | output A1 |
| 7 | demand; on this unit only set during DHW cylinder charging | |

---

## HG Parameters

Circuit `feuerung`. Reading uses ZZ=08 / PBSB=5022, writing uses ZZ=03 / PBSB=5023 with suffix `9d010000`.

| Parameter | Description | Range | Access |
|---|---|---|---|
| HG01 | Burner hysteresis | 5–25 K | r/w |
| HG06 | Pump mode | 0–2 | r/w |
| HG07 | Pump run-on time | 0–30 min | r/w |
| HG08 | Max flow temperature | 40–90 °C | r/w |
| HG09 | Burner lockout time | 1–30 min | r/w |
| HG10 | eBUS address | 1–4 | r |
| HG11 | DHW quick start | 10–60 °C | r |
| HG12 | Gas type (1 = natural gas, 0 = LPG) | 0–1 | r |
| HG13 | Input E1 function | 1–10; 0, 3, 4, 9 and 11 = no function | r/w |
| HG15 | DHW hysteresis | 1–30 K | r/w |
| HG16 | Min pump speed HC | 20–100 % | r/w |
| HG17 | Max pump speed HC | 20–100 % | r/w |
| HG21 | Min boiler temp | 20–60 °C, see disclaimer | r/w |
| HG22 | Max boiler temp | 50–90 °C | r/w |
| HG23 | DHW max temp (`tn385_hg23`) | 60–80 °C | r, [writing via broadcast](#writing-hg23-via-broadcast) |
| HG90 | Burner operating hours | h | r |
| HG91 | Burner starts | lower word | r |

Ranges: Wolf installation manual CGU-2/CGG-2 (3062159_1209); HG16, HG17 and HG22 are not listed there and come from the Wolf parameter list in ism7mqtt.

HG13 = 0 makes input E1 inactive: the contact no longer blocks heating (tested).

Example: read and write HG09 (burner lockout time in minutes):

```bash
echo "read -f -c feuerung hg09" | nc -w3 172.30.33.1 8888
echo "write -c feuerung hg09 7" | nc -w3 172.30.33.1 8888
```

ebusd confirms a write with `done` or `empty`; read the value back to be sure. The same works via MQTT: publish the value to `ebusd/feuerung/hg09/set`.

---

## Error History

Registers TN555–TN574: ten entries of two registers each, oldest first (TN555/556 … TN573/574); a new entry is appended at the end and the oldest drops out. Register 1: low byte = error number, high byte = sub-byte. Register 2 = value of TN552 when the entry was stored. TN552 appears to count mains-on hours (low word; TN553 = high word); on our unit it increments about every 3587 s (±2 s, measured over ~100 intervals), not every 3600 s. The sub-byte counts down the remaining time of the running counter hour in steps of roughly 20 s (about 180 → 0). Age of an entry ≈ (TN552 now − stored value) × 3587 s, refined with the sub-byte (an estimate, not an exact time).

| Message | Content |
|---|---|
| `hg_fehler_raw` / `hg_fehler_zeit` | newest entry (TN573/574, HG80 on the BM display) |
| `hg_fehler_s8_raw` / `hg_fehler_s8_zeit` | second newest entry (HG81) |
| … | |
| `hg_fehler_s0_raw` / `hg_fehler_s0_zeit` | oldest entry (HG89) |

```
error number = raw % 256
sub-byte     = raw // 256
```

Example: `hg_fehler_raw` = 5636 is error 4 with sub-byte 22.

---

## BM Control Module

### Operating mode (TN274)

| Value | Mode |
|---|---|
| 0 | Abgastest (chimney sweep) — do not write |
| 1 | Standby |
| 2 | Zeitautomatik (time program) |
| 3 | Ständiger Betrieb (permanent heating) |
| 4 | Absenkbetrieb (setback) |
| 5 | Sommerbetrieb (DHW only) |

```bash
echo "read -f tn274_mode_betriebsart" | nc -w3 172.30.33.1 8888
echo "write -c feuerung tn274_betriebsart_w Zeitautomatik" | nc -w3 172.30.33.1 8888
```

The write message has no value for 0 on purpose; ebusd rejects it. The new mode also shows on the BM display.

### Writing BM parameters

A-parameters of the BM can be written with a master-slave write (PBSB 5023, ID 00 + TelegramNr, no suffix, ebusd's own source address). Verified on A00 (TN271).

```bash
# read A00 (room influence factor)
echo "hex 35 5022 03 00 0f 01" | nc -w3 172.30.33.1 8888
# write A00 = 4 (value as low byte, high byte)
echo "hex 35 5023 05 00 0f 01 04 00" | nc -w3 172.30.33.1 8888
```

Always read the value back: an acknowledged telegram does not prove that the value was stored.

The DHW setpoint on the BM (TN19) and the operating mode (TN274) are written the same way.

### BM broadcasts (QQ=30, ZZ=fe, PBSB=5023)

The BM broadcasts some of its parameters every 10 minutes.

**Frame structure:** `30 fe 5023 09 [ID 3 bytes] [value 2 bytes, low byte first] 5d010000`

**ID:** `[check byte] [TelegramNr, low byte first]`. In broadcasts the check byte covers the value as well, so it changes with the value.

| TelegramNr | Parameter | Scale | Example |
|---|---|---|---|
| 385 | HG23 / A14 (DHW max temp) | 0.1 °C | `6c8101 8a02` = 65.0 °C |
| 271 | A00 (room influence factor) | 1 K/K | `440f01 0400` = 4 |
| 2560 | A09 (frost protection limit) | 0.1 °C | `28000a 9cff` = −10.0 °C |
| 35 | A10 (DHW parallel operation) | 0/1 | `f42300 0000` = off |
| 701 | A11 (summer/winter switchover by room temperature) | 0/1 | `acbd02 0000` = off |
| 702 | A12 (setback stop) | 0.1 °C | `08be02 38ff` = −20.0 °C |
| 276 | Active time program (0/1/2 = program 1/2/3) | 1 | `241401 0200` = program 3 |
| 65017 | Setpoint correction (left/right dial) | 0.1 | `14f9fd 2800` = +4.0 |

TelegramNr mapping source: ism7mqtt (`parameter.xml`, `converter.xml`).

### Writing HG23 via broadcast

HG23 (TN385) is held by both the BM and the CGG-2, and the BM periodically broadcasts its value (30 → fe, TelegramNr 385, every 10 minutes on our unit), overwriting the CGG-2's copy. A direct write to the CGG-2 (ZZ=03, suffix 9d010000) is therefore reverted within minutes. A broadcast with source 30 (suffix 5d010000) updates both copies and persists; this is the method in daily use since April.

```bash
# set HG23 to 65.0 °C (value in 0.1 °C, allowed 600-800)
V=650
echo "hex -s 30 fe502309248101$(printf '%02x%02x' $((V % 256)) $((V / 256)))5d010000" | nc -w3 172.30.33.1 8888
```

---

## Register IDs

A register ID consists of three bytes: `[check byte] [TelegramNr, low byte first]`. The check byte is a CRC8 (polynomial 0x5C, initial value 0) over the TelegramNr. The CGG-2 and the BM do not evaluate it for reading or writing (`00` works as well). Other Wolf devices differ: a COB-15 does not answer if the byte is wrong ([dktzde](https://github.com/dktzde/ebusd-configuration-wolf#evidence)), an FGB-K-28 answered a read of hg74 with a wrong byte (DragoSavov in [Discussion #779](https://github.com/john30/ebusd/discussions/779)). Most IDs in `15.csv` therefore carry the correct byte. Some older entries start with `cc` instead; this also allows ebusd to load the same register twice.

A register that returns `0x8000` has no valid value. That can mean "not present" or "no sensor fitted"; the answer does not tell which. Without a replacement value it shows up as 32768 or 3276.8.

---

## Home Assistant Integration

With the options from [Installation](#installation), sensors appear in Home Assistant via MQTT Discovery. `filter-name` in `mqtt-hassio.cfg` selects which messages are published as entities; `filter-seen = 5` also makes ebusd poll them automatically, so no separate polling automation is needed. ebusd reads one message per `--pollinterval` (default 5 s). For a faster update of a single value, trigger `read -f` yourself.

When updating from an older version of this repository: `hg80`–`hg89` are gone (they read the wrong registers) and are replaced by `hg_fehler_*`. The entities of `performance_pump`, `hg74` and `hg75` stay in Home Assistant until you delete their retained discovery topics (`homeassistant/sensor/ebusd_betrd_bm_performance_pump_0/config`, `…/ebusd_feuerung_hg74_gebl_drehzahl/config`, `…/ebusd_feuerung_hg75_ww_durchsatz/config`). All changes are listed in [CHANGELOG.md](CHANGELOG.md).

Not created automatically, because their names do not pass the filter: `no_of_firing`, `op_hrs_heating`, `op_hrs_supply`, `pwm_pumpe`, `fw_version_burner`, `tn371_bits`, the two `_high_word` registers, `tn274_betriebsart_w` and all broadcast messages. HG parameters appear as read-only sensors; write them as shown above.

To get one of the missing registers as a sensor, extend the filter with an additional ebusd option, for example for the pump speed and the outputs:

```
--mqttvar=filter-name+=|pwm_pumpe|tn371
```

In a shell, put the option in quotes because of the `|`; in the Home Assistant app, enter it without quotes. ebusd then polls these registers as well.

Broadcast messages are still published on MQTT. The outdoor temperature, for example, needs a manual sensor. Radio receiver and BM share the same topic, and the BM sends no temperature. For those messages the template returns nothing, and Home Assistant keeps the last value:

```yaml
mqtt:
  sensor:
    - name: "Outdoor temperature"
      unique_id: ebusd_outdoor_temperature
      state_topic: "ebusd/broadcast/datetime"
      value_template: >
        {% set v = value_json.outsidetemp.value %}
        {% if v is not none %}{{ v }}{% endif %}
      unit_of_measurement: "°C"
      device_class: temperature
      state_class: measurement
```

### Boiler data without polling (PBSB=0503)

The burner control and QQ=f1 broadcast boiler data continuously. `kessel_0503` (from QQ=03, about every 20 s) and `kessel_0503_f1` (from QQ=f1, about every 10 s) decode them passively:

| Field | Content |
|---|---|
| `stellgrad` | Burner modulation % (only from QQ=03) |
| `kessel` | Boiler temperature °C |
| `boiler` | DHW cylinder temperature °C |
| `aussen` | Outdoor temperature °C (only from QQ=f1) |
| `status` | From QQ=03: state number of the burner control, or a fault code if the alarm bit is set, see below. From QQ=f1: current demand, bit 0 = heating, bit 2 = DHW |
| `zustand` | From QQ=03: signal bits, see below. From QQ=f1: raw value |

**`status` from QQ=03** — values observed on this unit: 0 burner off (idle or waiting), 2, 3, 5 and 6 short start phase, 7 burner running (heating and DHW), 10 usually right after the burner stops. According to the eBUS specification, the byte holds a manufacturer-specific fault code instead when bit 7 of `zustand` is set; this has not occurred on this unit so far.

**`zustand` from QQ=03** — bits counted from 0; names from the eBUS specification (Application Layer, V1.6.1, service 05h 03h):

| Bit | Signal | On this unit |
|---|---|---|
| 0 | air pressure monitor | set from shortly before ignition until shortly after the burner stops |
| 1 | gas pressure monitor | never set |
| 2 | water flow sensor | never set |
| 3 | flame | matches |
| 4 | valve 1 | matches, always set together with bit 5 |
| 5 | valve 2 | matches, always set together with bit 4 |
| 6 | circulation pump (Umwälzpumpe) | set during heating and DHW demand and for up to about 1.5 minutes afterwards |
| 7 | alarm | not set in about 1,200 telegrams without a boiler fault |

### DHW one-time heating (1xWW)

A working solution, also outside the DHW schedule, is described in [this comment](https://github.com/dktzde/ebusd-configuration-wolf/issues/6#issuecomment-7084178366): time slot 3 of the current weekday releases DHW, and HG15 = 1 for a few seconds starts the burner. Script and Home Assistant package are included there. It requires time program 3 to be active on the BM.

---

## BM Clock Correction

The BM keeps its clock with a gold cap (supercapacitor) instead of a battery. When the clock is lost (for example after a power cut), the BM falls back to 01.10.2011 10:00 and the time has to be set again; with ebusd this can be done automatically, as shown below.

The BM accepts date/time broadcasts sent with source address `0f` (the address of the radio receiver). ebusd can set the source address with `hex -s`:

```bash
echo "hex -s 0f fe 07 00 09 00 80 $(date +'%S %M %H %d %m 0%u %y')" | nc -w3 172.30.33.1 8888
```

The bytes after `09` are: temperature (`00 80` = no value), second, minute, hour, day, month, weekday (01 = Monday … 07 = Sunday), year. Do not use `80 00` as temperature: that sets the outdoor temperature to +0.5 °C.

The BM changes between summer and winter time on its own (BM user manual, section 5.1, parameter A20 = ON); observed 25.10.2026: no deviation from the host clock after the changeover.

---

## Known Limitations

- **`temp_return`** (return temperature): no valid value on this unit; the register always returns 0x8000. Entry commented out in `15.csv`.
- **Registers without a value on this unit:** `pressure`, `ionisation`, `performance_pump`, `uflags4`, `uflags5`, `hg74`, `hg75` return a constant 0 or 0x8000 and are commented out in `15.csv`.
- **HG23**: a direct write to the CGG-2 does not persist, see [Writing HG23 via broadcast](#writing-hg23-via-broadcast).

---

## Acknowledgements

This configuration was developed by reverse engineering the Wolf CGG-2 eBUS protocol through live bus analysis, parameter correlation, and cross-referencing with Wolf SmartSet XML data.

Development was carried out with significant assistance from Claude (Anthropic AI), which supported protocol analysis, decoding, and documentation.

Community resources that contributed:
- [ebusd](https://github.com/john30/ebusd) — the daemon this configuration targets
- [ebusd Discussion #779](https://github.com/john30/ebusd/discussions/779) — Wolf hardware collection; findings by homa57 (BM operating mode TN274 at slave 35) and DragoSavov (register ID checksum, bit lists of TN370/TN371)
- [ism7mqtt](https://github.com/zivillian/ism7mqtt) — Wolf SmartSet parameter extraction (TelegramNr mapping)
- [puni2k/ebusd-configuration-wolf](https://github.com/puni2k/ebusd-configuration-wolf) — Wolf ebusd config collection (CGG-2 config merged in PR #12); source for the 32-bit counter pairs TN550/551 and TN552/553
- [dktzde/ebusd-configuration-wolf](https://github.com/dktzde/ebusd-configuration-wolf) — register ID checksum with a calculation tool, BM operating mode values and time programs
- [FHEM forum topic 95173](https://forum.fhem.de/index.php?topic=95173) (pink99panther) — source for `_templates.csv` field type definitions
- [FHEM forum topic 50352](https://forum.fhem.de/index.php?topic=50352.15) — groundwork on the Wolf eBUS protocol by hansg (R16, since 2017): write telegrams (PBSB 5023), checksum in the register ID and the 0503 field layout used in `broadcast.csv`; Binnesmann listed the BM broadcast parameters there, nickles changed the check byte on his R12 without a visible effect

---

## License

MIT License — see [LICENSE](LICENSE) file.

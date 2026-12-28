# Changelog

## 2026-12-28

README only, the configuration files are unchanged.

- Boiler data (0503): meaning of `status` and `zustand` added
- Bus layout: QQ=f1 is the BM
- Home Assistant: how to add sensors that do not pass the name filter
- Register IDs: corrected, not all other Wolf devices evaluate the check byte

## 2026-12-25

### Changes that affect existing setups

- `hg80`–`hg89` removed; they read the wrong registers. The error history is now in `hg_fehler_raw` / `hg_fehler_zeit` (newest entry) and `hg_fehler_s0_*` … `hg_fehler_s8_*` (oldest to second newest).
- `fw_version_burner` now shows the raw value; the divisor 100 was wrong (example: 7 instead of 0.07).
- `pressure`, `ionisation`, `performance_pump`, `uflags4`, `uflags5`, `hg74` and `hg75` commented out: they return a constant 0 or 0x8000 on this unit.
- `aussentemp_funk` removed from `broadcast.csv`; it never matched. The outdoor temperature is in `datetime`, field `outsidetemp`.

### Added

- Error history TN555–TN574
- BM operating mode TN274, read (`tn274_mode_betriebsart`) and write (`tn274_betriebsart_w`)
- Boiler status TN374, bit fields TN370 and TN371, exhaust fan speed TN914, HG23 (TN385)
- Upper words of the counters for burner starts (TN551) and mains-on hours (TN553)
- Boiler data from the 0503 broadcasts: `kessel_0503`, `kessel_0503_f1`

### Corrected

- The CGG-2 is a non-condensing boiler.
- README: bus layout, circuits, HG13 values, command for setting the BM clock, reason for not using `--scanconfig`, BM broadcast table, writing of HG23 and A-parameters
- `mqtt-hassio.cfg`: two type mappings without effect removed (`type_map-hex`, `type_map-UCH`)

### Documentation

- New README sections: register IDs and check byte, error history, BM operating mode, Home Assistant entities, credits
- Outdated protocol notes removed from `15.csv`

## 2026-06-06

- `15.csv`: unit K removed from HG01 and HG15

## 2026-05-26

- `15.csv`: commas removed from the comments of HG13 and HG21

## 2026-05-22

- Initial release

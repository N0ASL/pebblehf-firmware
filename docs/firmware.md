# Fork notes: building the firmware

`usdx.ino` in the repo root is N4FFF's Pebble HF firmware (currently 1.0.8: N4FFF's `band-variants` code, see the end of this page), unchanged except for this fork's additions, which sit behind build switches. By default this fork's switches are on and `DIAG` is off; commenting out `WSPR_BEACON`, `FREQ_PRESETS`, `MENU_WRAP`, `TX_TIMEOUT` and `VERSION_TAG` and restoring `DIAG` gives N4FFF's 1.0.8 build. `VERSION_TAG` (`-N0ASL`) is appended to the version in menu 10.1 (`10.1 1.0.8-N0ASL`, with the compile date on line 2) and shown on line 2 at start-up.

## Changes from N4FFF's 1.0.8

Bands: the band is chosen at build time with N4FFF's `BAND_xx` lines near the top of `usdx.ino` (20 m when none is on; 40, 30, 20, 17, 15, 12 and 10 m are available). The WSPR frequency and the preset factory slots follow that choice. Only 20 m and 40 m hex files are released, and only 20 m has been tried by me; the other bands have not been on a radio.

WSPR beacon (`WSPR_BEACON`): stand-alone beacon on the band's WSPR frequency (14.0971 MHz on 20 m, 7.0401 MHz on 40 m; `WSPR_FREQ` has a value for every `BAND_xx`). Menu 5.0 WSPR Menu opens 5.1 Call, 5.2 Grid, 5.3 Power, 5.4 TX %, 5.5 Offset (-90 to +90 Hz or Random), 5.6 Max TX and 5.7 Beacon. Manual sync with SELECT on an even minute; the display shows only beacon data; any button or PTT stops it; clicking 5.7 arms it and closes the menu (it transmits only after the SELECT sync click); `WSPR done` after the last transmission. See [wspr-beacon.md](wspr-beacon.md).

Presets (`FREQ_PRESETS`): 8 saved frequencies and modes (LSB, USB, CW, FM or AM), picker opened by SELECT or menu 1.14; double-click of the Tuning Knob swaps VFO A/B; both the swap and a jump to a preset turn RIT off. The factory slots follow the band: 20 m and 40 m have five each, the other bands start empty. The picker marks the active VFO with the same small a/b as the main screen. See [presets.md](presets.md).

TX Timeout (`TX_TIMEOUT`): menu 3.6, Off/1/2/3/5/10 minutes for a straight key or PTT held down. It does not cover VOX transmit, the iambic keyer, CQ messages or the beacon.

Menu scrolling (`MENU_WRAP`): the menu list wraps from the last item to the first and back.

Other: `-N0ASL` version tag (`VERSION_TAG`), `DIAG` off by default, splash screen pause restored.

EEPROM: presets 0x3D0-0x3EF; WSPR settings 0x3F0-0x3FD and TX timeout 0x3FE. Existing settings and calibration do not move, so they survive flashing.

Status (19 Oct 2026): everything listed above has been tried on a V2.5 20 m radio. The byte-identical build with all switches off is a build comparison, not a radio test.

Status (25 Nov 2026): the move to 1.0.8 and the per-band WSPR frequency and presets are built and host-tested only. The 20 m build's hex differs from the tried 1.0.7-N0ASL release only in the version text and the initial value of `freq` (from 1.0.8). The 40 m and other band builds have not been on a radio.

Status (25 Nov 2026, evening): the 20 m 1.0.8-N0ASL hex was flashed on the V2.5. Version screen, tuning and receive, presets and A/B swap checked. The beacon was not re-run on air (20 m was closed at night); its code and 20 m frequency are unchanged from the October on-air test.

Size of the default build: 31,702 bytes of flash (98 %), 1,211 bytes RAM, 837 bytes left for the stack. 40 m: 31,700; 30 m: 31,702; 17, 15 and 12 m: 31,628; 10 m: 31,624 (the bands with empty preset slots come out slightly smaller).

## Beacon-only build with DIAG on

To keep the start-up self-test (`DIAG`) and try the WSPR beacon on its own, build with only `WSPR_BEACON` and `DIAG` switched on (`FREQ_PRESETS`, `TX_TIMEOUT` and `MENU_WRAP` off). That comes to about 30.7 KB of the 32,256-byte limit (compiled, not flashed on a radio). The full set of this fork's features plus `DIAG` does not fit in the flash.

## Updating from upstream

This fork's history is not connected to N4FFF's (it started from a copy), so upstream changes come in commit by commit:

```
git remote add upstream https://github.com/mspiceland/usdx-pebblehf
git fetch upstream
git cherry-pick <commit>
```

1.0.8 came in this way from commit fbb5895 on N4FFF's `band-variants` branch.

## Building

Arduino IDE or arduino-cli, board "Arduino Uno" (ATmega328P). The Arduino IDE wants the sketch folder named like the file, so put `usdx.ino` in a folder called `usdx`. Program with an ISP programmer (see `PROGRAMMING.md`); there is no bootloader.

Before the first flash of a self-built image, back up what is on the radio:

```
avrdude -c <programmer> -p m328p -U flash:r:pebble_backup.hex:i -U eeprom:r:pebble_eeprom.hex:i
```

Do not change the fuses (factory: lfuse 0xFF, hfuse 0xD6, efuse 0xFD).

## Flash and RAM (measured 17 Oct 2026)

avr-gcc 7.3.0, ArduinoCore-avr 1.8.6, board "Arduino Uno" (32,256 bytes flash usable, 2,048 bytes RAM). The Arduino IDE may differ by a few hundred bytes.

| Build of 1.0.7 | Flash | RAM used | RAM left for stack |
|---|---|---|---|
| Official (DIAG, KEYER, CW decoder, VOX, …) | 26,894 (83%) | 1,022 | 1,026 |
| without `DIAG` | 25,578 | 1,022 | 1,026 |

Free flash in N4FFF's 1.0.7 build: **≈5.4 KB**. This fork turns DIAG off to make room for the beacon.

### This fork's switches

| Switch | Adds | Flash | RAM left for stack |
|---|---|---|---|
| `WSPR_BEACON` | stand-alone WSPR beacon, menu 5.0 WSPR Menu with items 5.1–5.7 ([docs](wspr-beacon.md)) | +3,824 (30,718 total) | 847 |
| `WSPR_BEACON`, `DIAG` off | as above, without the startup self-test | 29,402 total | 847 |
| `MENU_WRAP` | the menu scrolls round (past the last item comes the first, and the other way) | about +20 | 833 |
| `FREQ_PRESETS` | 8 frequency presets, menu 1.14 Presets,, Select opens the picker, Tuning Knob goes, Select stores; Tuning Knob double click swaps A/B ([docs](presets.md)) | +1,142 | 833 (with the beacon) |
| `TX_TIMEOUT` | menu 3.6 TX Timeout (Off/1/2/3/5/10 min) for manual key/PTT transmit; the beacon is not affected | about +300 with the beacon menu changes | 829 |
| fork default: beacon, presets, TX timeout, `DIAG` off | | 31,702 total (98%) | 837 |

Compiler flags: the Arduino AVR core already builds with `-Os`, LTO and section garbage collection. `-mcall-prologues` would save about 560 bytes but slows every function entry and exit, which is risky for the sample-rate-critical receive/transmit code, so it is not used.

With this fork's switches off (`WSPR_BEACON`, `FREQ_PRESETS`, `MENU_WRAP`, `VERSION_TAG`, `TX_TIMEOUT`) and `DIAG` on, the build is byte-identical to N4FFF's 1.0.8 (checked 25 Nov 2026 for both 20 m and 40 m: 26,894 and 26,892 bytes). The sizes in the tables above were measured on 1.0.7; 1.0.8 does not change them for 20 m.

Host tests: `python3 test/wspr_encoder_test.py`, `python3 test/wspr_beacon_sim.py`, `python3 test/preset_test.py`, `python3 test/menu_nav_test.py` (need a C++ compiler).

### Built-in optional switches (already in the source, off in the Pebble HF build)

Measured as single additions to N4FFF's 1.0.7 build:

| Switch | Adds | Flash | Note |
|---|---|---|---|
| `CAT` | Kenwood TS-480 style CAT on the UART (shared with LCD D4/D5) | +4,080 | was on in upstream uSDX; drives PC2 (Pebble mic input) around LCD writes, see hardware notes |
| `CAT` + `CAT_EXT` | + remote buttons (`UK`), display read (`UD`) | +4,850 | |
| `CW_MESSAGE` | one CW memory with knob text editor, "CQ Interval" repeat | +1,060 | was on in upstream uSDX |
| `CW_MESSAGE_EXT` | six 48-character memories | +1,462 | +240 bytes RAM |
| `FAST_AGC` | fast AGC option | +340 | |
| `CLOCK` | hh:mm:ss since power-on in the S-meter area (cannot be set) | +306 | |
| `MODE_BUTTON_CHANGE` | right button cycles LSB/USB/CW | +266 | N4FFF addition, not in upstream |
| `VSS_METER` | supply voltage in the S-meter area | +70 | needs 1 MΩ from 12 V to PC3 |
| `CW_INTERMEDIATE` | decoder shows partial characters | +20 | was on in upstream uSDX |

1.0.8 is N4FFF's `band-variants` branch (not yet merged into `main` or released there). WB2CBA's hardware repo publishes it as two files, `PEBBLEHF_20m.ino` and `PEBBLEHF_40m.ino`, identical except for which band switch is on. This fork includes it since 25 Nov 2026. Compared with 1.0.7 it adds only compile-time band selection, `BAND_40M` to `BAND_10M` (40, 30, 20, 17, 15, 12 and 10 m), which sets the tuning limits, the power-on frequency and the default sideband.

## Startup self-test (DIAG)

Runs once at power-up: checks the 5 V rail (4.8–5.2 V), 3.3 V rail, AVCC, mic and receiver (I/Q) bias, Si5351 I2C speed and a 1000-write I2C error test. A failure shows e.g. `!!V5.0=4.7V` on line 2 for 1.5 s, then the radio starts normally. Nothing is shown when all checks pass.

## CAT reference (not used in this fork's builds)

| Command | Meaning |
|---|---|
| `FA;` / `FA00014074000;` | read / set VFO A (11 digits, Hz). **Set is not clamped to the band** |
| `IF;` `ID;` | status, radio ID |
| `MD;` / `MDn;` | mode: 1 LSB, 2 USB, 3 CW (4/5 = FM/AM, not Pebble modes) |
| `TX;` … `RX;` | transmit / receive (no timeout in the firmware) |

38400 baud. Each complete command stalls the main loop 10 ms, and LCD writes wait for serial traffic while CAT is active.

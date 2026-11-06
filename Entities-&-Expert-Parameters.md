# Entities & Expert Parameters

Home Assistant creates entity IDs from the device and entity names. Renaming a
device or migrating from an older release can therefore produce IDs that differ
from examples. Use **Developer tools → States** to copy the actual ID.

## Device layout

The integration assigns values to the physical WCM devices instead of putting
everything on one generic device:

- **Therme / Kessel** — burner, boiler, domestic-hot-water, plant and global
  diagnostic values.
- **HK1 · WTC / FS1** — the heating circuit integrated in the WTC, physical bus
  `0`.
- **HK2 · Radiatoren / FS2** — extension circuit on physical bus `1`.
- **HK3 · FBH / FS3** — extension circuit on physical bus `2`.

Only detected heating circuits create entities. Older installations can retain
legacy entity IDs: the physical FS2 circuit may contain `hk1` and FS3 may
contain `hk2` in their IDs. The displayed device assignment and physical bus
are authoritative.

## Entity types

### Sensors

Examples include Status, outside and flow temperatures, domestic-hot-water
temperature, burner phase, flame, pump, heating demand, burner hours and cycle
count. The exact set depends on the WTC-G/WTC-OB profile and controller
configuration.

`Status` is an enum sensor:

- `normal` — no reported fault or warning;
- `code_11`, `code_12`, ... — a mapped WTC fault or warning code;
- `unknown_<value>` — an unrecognised raw value retained for diagnosis.

The frontend translates known states into readable descriptions. Automations
must compare the internal state, not parse the displayed translated text.

### Writable settings

Supported configuration values are exposed as `number` or `select` entities.
They always show the current readback, but changes are rejected while the
integration is in its default read-only mode. Enable **Allow writes to WCM-COM
(expert mode)** only when configuration changes from Home Assistant are
intended.

Legacy read-only sensor counterparts remain available by entity ID for
compatibility with old dashboards and history, but are hidden from normal UI
surfaces.

### Calendars and time programs

Optional calendar entities show the effective active schedule for every
detected circuit and one global hot-water schedule. Circulation appears only
when the controller exposes a usable circulation signal. See
[Time Programs](./Time-Programs) for the panel, dashboard card and actions.

### Firmware update entity

The installed WCM-COM firmware remains visible in device information. A
read-only update entity is created only after **Allow automatic firmware
checks** is enabled. It reports availability; installation is never offered.

## Expert parameters

Expert values are model-dependent diagnostic/configuration entities. The WTC-G
profile currently includes, among others:

| Menu | Telegram ID | Meaning | Unit |
| --- | ---: | --- | --- |
| P10 | 3794 | Device configuration | text |
| P12 | 376 | Boiler address | — |
| P18 | 3102 | Special heating level | °C |
| P20 | 3103 | Outside-sensor correction | K |
| P23 | 2560 | Facility frost protection | °C |
| P30 | 31 | Minimum flow target | °C |
| P31 | 39 | Maximum flow target | °C |
| P32 | 34 | Flow switching differential | K |
| P34 | 323 | Burner cycle lock | min |
| P37 | 319 | Maximum heating output | % |
| P38 | 345 | Maximum hot-water output | % |
| P52 | 384 | Maximum hot-water charge time | min |

WTC-OB uses a different model-specific set where required, including its own
P37 maximum-heating-output telegram. Do not assume that a parameter or range
from WTC-G applies to WTC-OB.

An unsupported parameter can be `unavailable`; this does not by itself mean
that communication with the controller failed.

## Context attributes

Public sensors, numbers, selects, calendars and firmware entities with a known
meaning expose contextual attributes such as:

- original WCM menu reference;
- telegram ID, bus and module;
- description and conversion notes;
- supported range and write status;
- whether a value is derived.

Inspect them under **Developer tools → States**. Text follows Home Assistant's
configured German or English language.

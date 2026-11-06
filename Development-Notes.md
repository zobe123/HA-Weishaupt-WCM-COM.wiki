# Development Notes

This page describes the current architecture at a high level. The code and
tests remain the source of truth.

## Main modules

- `const.py` — profile-aware parameter metadata and integration constants.
- `protocol.py` — request grouping, telegram limits and response resolution.
- `weishaupt_api.py` — synchronous HTTP/CoCo transport, decoding and writes.
- `__init__.py` — config-entry setup, circuit detection, coordinator and
  action registration.
- `device_model.py` — entity-to-device and physical-bus routing.
- `sensor.py`, `number.py`, `select.py`, `calendar.py`, `update.py` — Home
  Assistant entity platforms.
- `time_program.py` — schedule addressing, validation, encoding and decoding.
- `time_program_manager.py` — async cache, request deduplication and write
  orchestration.
- `frontend.py` and `frontend/` — WebSocket endpoints and bundled panel/card.
- `entity_help.py` and `translations/` — context attributes and localization.

## Profiles and physical buses

Configuration explicitly selects WTC-G or WTC-OB. `parameters_for_profile()`
filters model-specific metadata, while a startup probe independently detects
the available heating-circuit buses:

- bus 0: integrated WTC-HC1 / FS1;
- bus 1: HC2 / FS2;
- bus 2: HC3 / FS3.

Do not infer the heat-generator profile from a heating-circuit response and do
not treat old entity-ID fragments as physical bus numbers.

## CoCo telegrams

Requests use `/parameter.json` and eight-field telegrams:

```text
[module_type, bus, command, parameter_id, index, protocol, data_low, data_high]
```

Read command is `1`; write command is `2`. Metadata can additionally carry
`page`, `request_group`, `profile`, `bus`, `modultyp`, conversion type and
capability flags. `page` and `request_group` describe browser/request context;
they are not copied blindly into telegram fields.

`protocol.split_request_groups()` preserves WebUI grouping and the controller's
maximum of 20 read telegrams per HTTP request. Responses are matched within the
request group by parameter ID, bus and module type. This matters because the
same parameter ID can have different meanings in another context.

## Concurrency and polling

The HTTP API is synchronous and runs in Home Assistant executor jobs. A shared
transport lock serializes polling, firmware access, schedule reads and writes
because the WCM-COM web server cannot reliably handle concurrent requests.

The normal DataUpdateCoordinator poll does not load every weekly schedule.
`TimeProgramManager` loads schedules on demand, caches the last successful
result for five minutes and deduplicates concurrent readers. A narrowly scoped
retry handles a known omitted-schedule-value response; unrelated communication
errors remain visible.

## Write safety

Writes are disabled by default and checked again by action/entity handlers.
Firmware lookup has an independent permission and never installs firmware.

Time-program writes validate a complete day before sending anything. The API
holds the shared lock while it:

1. reads and stores the original three windows;
2. writes the replacement values;
3. reads them back and verifies the result;
4. restores and verifies the original day if the update fails.

Configuration entities similarly keep the visible `number`/`select` as the
canonical readback while hidden legacy sensors preserve compatibility.

## Adding or changing a parameter

1. Prove the wire address and conversion from the original WCM-COM XML/JS,
   device WebUI and, where available, official manuals.
2. Add profile, page, request group, bus and module metadata to `const.py`.
3. Add decoding/encoding only in the appropriate transport or entity layer.
4. Add German and English entity/state translations and context help.
5. Cover request grouping, conversion, platform behavior and profile routing
   with tests.
6. Validate against real hardware for writes or model-specific behavior.

Avoid copying factory defaults between WTC models unless they are proven for
all supported appliances.

## Tests and release checks

The repository separates dependency-light regression tests from tests that run
with Home Assistant installed. Frontend tests execute the bundled JavaScript in
a browser-like runtime and cover both the sidebar panel and dashboard card.

Before release, run the repository's documented test suites plus Python/JSON
and JavaScript syntax checks, `git diff --check`, hassfest and HACS validation.
GitHub Actions must pass for the exact commit before creating a release tag.

## Reverse-engineering reference

[Reverse-Engineering Values](./Reverse-Engineering-Values) is an evidence table,
not a public API contract. Rows may be incomplete or model-specific. Promote a
value into the integration only after verifying its page, parameter ID, bus,
module, scaling and supported profile.

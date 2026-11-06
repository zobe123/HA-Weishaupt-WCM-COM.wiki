# Time Programs

The integration can display and, with explicit write permission, edit WCM-COM
weekly programs. Enable **Show time-program panel** in the integration options
to add **Weishaupt Time Programs** to the Home Assistant sidebar.

## Overview

The default view shows all currently active heating programs together with the
hot-water program. Equal weekdays are grouped into compact 24-hour timelines.
Circuits without an active heating program are shown without performing an
unnecessary schedule read.

Operating-mode badges follow the WCM-FS manual:

- active P1/P2/P3: sun during a heating interval, moon outside it;
- Normal: sun;
- Reduced: moon;
- Standby: power symbol;
- Summer: parasol;
- modes without a documented symbol remain text-only.

## Cache and refresh behavior

Each schedule has a five-minute freshness window. The last successful value is
shown immediately even when it is older, then refreshed in the background.
Concurrent requests for the same schedule are deduplicated. The
**Refresh** button forces a new read and the view displays the oldest update
time represented on screen.

This cache is separate from the normal coordinator polling and avoids turning
one panel visit into repeated controller reads.

## All programs editor

Open **All programs** to select:

- heating program 1, 2 or 3 for any detected physical circuit;
- hot water;
- circulation, when the controller exposes a usable circulation signal.

Each day supports up to three non-overlapping windows in 15-minute steps.
Copying a day, clearing days and applying edited windows require **Allow writes
to WCM-COM (expert mode)**.

Writes run under the shared device lock, are read back and verified. If
verification fails, the integration attempts to restore the previous complete
day before reporting the error.

## Dashboard card

The same UI can be added to a dashboard as a custom card:

```yaml
type: custom:weishaupt-time-program-card
title: Weishaupt time programs
```

The frontend module is registered by the integration; no separate card
repository is required. If the browser reports that the custom element does
not exist after an update, perform a hard refresh or restart the Home Assistant
mobile app.

## Calendar entities

Enable **Expose active programs as calendar entities** to create read-only
calendars for the effective schedules of detected circuits and hot water.
Circulation is added only when available. These calendars show the active
program; they do not replace the weekly editor.

## Actions

The integration registers these actions:

- `weishaupt_wcm_com.set_time_program_day` — replace all windows of one day;
- `weishaupt_wcm_com.copy_time_program_day` — copy one day to one or more
  targets;
- `weishaupt_wcm_com.clear_time_program_days` — disable all windows on selected
  days.

The heating-circuit value is the physical WCM-FS bus:

- `0`: WTC-HC1 / FS1;
- `1`: HC2 / FS2;
- `2`: HC3 / FS3.

Hot-water and circulation actions are routed to their detected owner. Use the
Home Assistant action editor to see current fields and validation before
building an automation.

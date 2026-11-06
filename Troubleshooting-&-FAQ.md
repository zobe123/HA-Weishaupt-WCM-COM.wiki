# Troubleshooting & FAQ

## The integration cannot connect

1. Open the WCM-COM WebUI from the Home Assistant host or the same network.
2. Verify host/IP, username and password under **Settings → Devices & services
   → Weishaupt WCM-COM → Reconfigure**.
3. Prefer a stable DHCP reservation or a local DNS name.
4. Check that no proxy, VLAN rule or firewall blocks Home Assistant from
   reaching the controller.

Authentication changes should be handled through Reconfigure; removing and
re-adding the entry is normally unnecessary.

## "Server busy" or HTML instead of JSON

The WCM-COM has limited request capacity. If logs show a busy response or HTML:

- **increase** the scan interval; a larger number means fewer polls;
- close other tools that continuously query the WCM-COM WebUI;
- avoid repeatedly forcing time-program refreshes;
- wait for the integration's retry instead of reloading it several times.

## A value is `unavailable` or shows −100 °C

The controller uses values such as −100 °C as a no-value marker for some
temperatures. The integration rejects those values and exposes `unavailable`
when no previous valid value exists. Unsupported expert or circulation
parameters can also remain unavailable without indicating a general failure.

## A heating circuit is missing or assigned incorrectly

The integration detects physical buses independently:

- bus 0: WTC-HC1 / FS1;
- bus 1: HC2 / FS2;
- bus 2: HC3 / FS3.

Download diagnostics from the integration entry and check
`detected_heating_circuit_buses`, `requested_boiler_profile` and
`active_boiler_profile`. If the profile is wrong, select WTC-G or WTC-OB under
Reconfigure. Diagnostics intentionally omit credentials and write capability.

Legacy entity IDs can retain old `hk1`/`hk2` fragments even though the entity
is now assigned to the correct displayed device. Do not rename IDs solely to
match the physical circuit unless dependent automations are updated too.

## A setting is visible but cannot be changed

This is expected in the default read-only mode. Enable **Allow writes to
WCM-COM (expert mode)** in the integration options only if writes are intended.
The setting remains readable when write mode is disabled.

## The firmware update entity is missing

The installed firmware version is always available in device information. The
online-check update entity exists only while **Allow automatic firmware
checks** is enabled. This separate permission sends a search command but never
installs an update.

## The time-program page is slow or initially empty

The first read of a schedule requires controller telegrams. Later visits show
the cached value immediately and refresh stale data in the background. Active
programs load independently, so one slow circuit does not block the others.

If the panel itself is missing or looks like an older release:

1. verify that **Show time-program panel** is enabled;
2. restart Home Assistant after installing the integration;
3. hard-refresh the browser or fully restart the mobile app;
4. avoid adding the frontend resource manually—the integration registers it.

## Hidden duplicate entities

Writable `number` and `select` entities are the canonical UI entities. Their
legacy read-only sensor counterparts remain registered for compatibility but
are hidden. Some technical hot-water duplicates are disabled by default. This
is intentional and prevents duplicate controls.

## Enable debug logging

Start with Home Assistant's integration diagnostics. For additional logs, add:

```yaml
logger:
  default: warning
  logs:
    custom_components.weishaupt_wcm_com: debug
```

Restart Home Assistant after changing `configuration.yaml`. The integration
option **Enable advanced logging** adds protocol-specific detail and should be
enabled only while diagnosing a problem.

Before opening an issue, include the integration version, Home Assistant
version, selected WTC profile, relevant sanitized log lines and downloaded
diagnostics. Never publish credentials or an unredacted controller response
that contains private network information.

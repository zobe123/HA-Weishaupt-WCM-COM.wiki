# Installation & Setup

## Requirements

- A supported Home Assistant installation with Python 3.11 or newer.
- A Weishaupt WCM-COM reachable from Home Assistant over the local network.
- The WCM-COM IP address and, if configured, its username and password.
- The correct heat-generator profile: **WTC-G** or **WTC-OB**.

## Install with HACS

1. Open **HACS → Integrations**.
2. Search for **Weishaupt WCM-COM** and install it.
3. If it is not yet available in the default store, open the HACS menu,
   select **Custom repositories** and add:
   - Repository: `https://github.com/zobe123/HA-Weishaupt-WCM-COM`
   - Category: `Integration`
4. Restart Home Assistant.

## Manual installation

Clone the repository somewhere outside `custom_components`, then copy only the
integration directory:

```bash
git clone https://github.com/zobe123/HA-Weishaupt-WCM-COM
mkdir -p ~/.homeassistant/custom_components
cp -r HA-Weishaupt-WCM-COM/custom_components/weishaupt_wcm_com \
  ~/.homeassistant/custom_components/
```

Restart Home Assistant after copying or updating the files.

## Initial configuration

1. Open **Settings → Devices & services → Add integration**.
2. Search for **Weishaupt WCM-COM**.
3. Enter the WCM-COM host or IP address and optional credentials.
4. Select **WTC-G** or **WTC-OB**. This controls model-specific parameters;
   heating circuits are detected independently.
5. Submit the form. Only installed circuits create entities.

One WCM-COM entry can be configured per Home Assistant installation.

## Reconfigure and options

Open **Settings → Devices & services → Weishaupt WCM-COM → Configure** to
change:

- host, username and password;
- WTC-G/WTC-OB heat-generator profile;
- scan interval (10–3600 seconds);
- expert write permission;
- automatic firmware-check permission;
- advanced protocol logging;
- sidebar time-program panel;
- active-program calendar entities;
- the legacy external-gas-meter selector.

The external-gas-meter selector is retained for configuration compatibility,
but release 1.5.3 no longer renders that value in the time-program header and
does not create a consumption entity from it.

The integration reloads automatically after an option changes.

### Read-only and write permissions

The default is read-only. Configuration entities remain visible, but Home
Assistant rejects writes until **Allow writes to WCM-COM (expert mode)** is
enabled. Time-program editing and the related actions also require this option.

Firmware lookup has a separate permission. Enabling **Allow automatic firmware
checks** sends one search command to the controller once per day and creates a
read-only update entity. It does not install firmware or change heating
settings.

## Updating

- HACS: install the offered update and restart Home Assistant if HACS requests
  it.
- Manual install: pull or download the new release, replace only
  `custom_components/weishaupt_wcm_com`, then restart Home Assistant.

After a frontend update, perform a hard refresh in the browser or fully close
and reopen the Home Assistant mobile app if an old panel is still cached.

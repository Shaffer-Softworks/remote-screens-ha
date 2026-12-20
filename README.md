# Remote Screens for Home Assistant

The Home Assistant integration for [Remote Screens](https://github.com/Shaffer-Softworks/remote-screens), which
draws wall screens on Android tablets. It adds entities and services for each screen and tablet, so automations
can send notifications, open pages, wake a tablet and change its settings.

It needs the Remote Screens add-on (or the server in Docker) and the tablet app. Both are in the
[remote-screens](https://github.com/Shaffer-Softworks/remote-screens) repository. The full guide is the
[wiki](https://github.com/Shaffer-Softworks/remote-screens/wiki).

## Install

1. Install the [Remote Screens add-on](https://github.com/Shaffer-Softworks/remote-screens#install) first.
2. In HACS, add `https://github.com/Shaffer-Softworks/remote-screens-ha` as a custom repository of type
   *Integration*, or use this button:

   [![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Shaffer-Softworks&repository=remote-screens-ha&category=integration)
3. Download **Remote Screens** and restart Home Assistant. The add-on announces itself, so Home Assistant then
   offers to set the integration up.

Without HACS, copy `custom_components/remote_screens/` into Home Assistant's `config/custom_components/` folder
and restart.

### Moving from the remote-screens repository

The integration used to be installed from `Shaffer-Softworks/remote-screens`. To switch:

1. In HACS, remove the old Remote Screens integration repository.
2. Add this one as above, download it, and restart Home Assistant.

Do not delete Remote Screens under **Settings → Devices & services**. The integration's domain is the same, so its
setup, devices and entities carry over.

## Versions

The integration and the add-on have their own versions. Integration tags are bare (`0.2.54`), and the number is in
`custom_components/remote_screens/manifest.json`. To release, run **Actions → Create release** with the new version.

## Development

```sh
python -m pip install -r requirements_test.txt   # Python 3.13
python -m pytest
node --test custom_components/remote_screens/frontend/intercom-card.test.cjs
```

## License

[Apache License 2.0](LICENSE)

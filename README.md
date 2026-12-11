# Homer for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Homer](https://github.com/homer-dashboard/homer) — the
open-source static homepage/dashboard for a home server:
keep links to all your services and apps on one simple
page, configured from a single YAML file, with search,
grouping, themes and smart cards — for TerraMaster NAS
devices running TOS 7.0+.

Single container, no external database. Packaged from the
official Homer container image, `b4bz/homer:v26.12.1`.
The configuration directory (`config.yml` and custom
assets) is stored in the TOS data folder.

## License

Homer is licensed under the **Apache-2.0** license; see
`upstream-LICENSE.txt`. There is no commercial carve-out
in the shipped image.

## First run

No login is configured: Homer has no authentication of
its own, so anyone who can reach the port can view the
dashboard and the links on it. Use it only on a trusted
LAN and do not expose it beyond the LAN. On first start
the example `config.yml` and assets are installed into
the TOS data folder; edit `config.yml` there to list your
services. The data folder must be writable by the
container user (uid/gid 1000) for that first install.
Back the folder up with the rest of the NAS data and keep
it private, as `config.yml` can contain API keys for
Homer's smart cards.

Only the web interface port is published (18138 → 8080).

## Package contents

The submitted package (`homer-fe2131art.tar.gz`, attached
to this repository's Releases) follows the TOS 7
Application Development Guide: `config.ini`,
`homer-fe2131art.lang`, `homer-fe2131art.svg` and
`docker-compose.yml` at the archive root. Rebuild it
deterministically with:

```bash
python3 build_packages.py
```

## Support

- Homer project:
  https://github.com/homer-dashboard/homer

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-homer#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.

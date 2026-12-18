# rgallery for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for rgallery 0.0.12,
packaged unmodified from the official upstream Docker image.
Official site: https://rgallery.app
Help / documentation: https://github.com/robbymilo/rgallery
Source repository: https://github.com/fe2131-art/tos-rgallery
Publisher: fe2131-art

## Package contents

The submitted package (`rgallery-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `rgallery-fe2131art.lang`, `rgallery-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-rgallery#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-rgallery (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: (1) Map tiles (main map): by default the map uses a built-in low-resolution offline tile server, so no tile fetch leaves the NAS; only when an admin sets RGALLERY_TILE_SERVER does the browser fetch tiles from that server (for example Thunderforest, which needs an account and API key). No tile server is configured in this package. (2) Photo-detail location map: the frontend hardcodes tile.thunderforest.com for the map shown with GPS-tagged photo details, so the viewer's browser requests tiles there whenever such a photo is opened (no API key is set, so no tiles are shown; only tile coordinates are sent, no photos or personal data). This cannot be changed with --tile-server. (3) Reverse geocoding: runs locally against a bundled dataset (default Provinces10) without external API calls; no location service is configured. (4) Telemetry / automatic update check: none. A full source grep of the upstream v0.0.12 tree found no update-check, telemetry or analytics code; updates are manual. (5) Admin API keys: only when an admin creates one in the admin page can it be used to start scans and similar calls; no key is created or set in this package. (6) Resize service: RGALLERY_RESIZE_SERVICE is not set; single container only. (7) No SMTP is configured in this package. This package is not affiliated with or endorsed by the rgallery project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: (1) Map tiles (main map): by default the map uses a built-in low-resolution offline tile server, so no tile fetch leaves the NAS; only when an admin sets RGALLERY_TILE_SERVER does the browser fetch tiles from that server (for example Thunderforest, which needs an account and API key). No tile server is configured in this package. (2) Photo-detail location map: the frontend hardcodes tile.thunderforest.com for the map shown with GPS-tagged photo details, so the viewer's browser requests tiles there whenever such a photo is opened (no API key is set, so no tiles are shown; only tile coordinates are sent, no photos or personal data). This cannot be changed with --tile-server. (3) Reverse geocoding: runs locally against a bundled dataset (default Provinces10) without external API calls; no location service is configured. (4) Telemetry / automatic update check: none. A full source grep of the upstream v0.0.12 tree found no update-check, telemetry or analytics code; updates are manual. (5) Admin API keys: only when an admin creates one in the admin page can it be used to start scans and similar calls; no key is created or set in this package. (6) Resize service: RGALLERY_RESIZE_SERVICE is not set; single container only. (7) No SMTP is configured in this package. This package is not affiliated with or endorsed by the rgallery project.

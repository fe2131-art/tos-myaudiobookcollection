# myaudiobookcollection for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for myaudiobookcollection 2.15.150,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/starf0x/my-audiobook-collection
Help / documentation: https://github.com/starf0x/my-audiobook-collection
Source repository: https://github.com/fe2131-art/tos-myaudiobookcollection
Publisher: fe2131-art

## Package contents

The submitted package (`myaudiobookcollection-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `myaudiobookcollection-fe2131art.lang`, `myaudiobookcollection-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-myaudiobookcollection#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-myaudiobookcollection (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: by default this package contacts no external service. (1) Google Books API (books.googleapis.com, Google's global infrastructure, US catalogue by default): only when you ask the app to look up missing metadata for a book, and only if a Google Books API key is configured. No key is set in this package, so lookups are unavailable until you add one. The request sends only the title, author or ISBN query text; the reply is public book metadata (title, author, description, cover). No account, listener or library data is sent. (2) Wikidata (query.wikidata.org): only when you open 'Series to complete'; the request sends only the series name, needs no key and no personal data; the reply lists the volumes of that series. Wikipedia links open in your browser only; the server makes no request for them. (3) Anonymous usage reporting is disabled in this package (USAGE_OPTOUT=1); if re-enabled it would send, once a day and after an update, the app version, that it runs in Docker, days running and a random per-install id to the author's server - never the server name, book titles or listener data. (4) Music Assistant and Home Assistant integrations are optional and off by default (no MA_TOKEN or Home Assistant token is set): enabling them lets those systems read the collection over the LAN. No analytics, telemetry or update checks otherwise.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: by default this package contacts no external service. (1) Google Books API (books.googleapis.com, Google's global infrastructure, US catalogue by default): only when you ask the app to look up missing metadata for a book, and only if a Google Books API key is configured. No key is set in this package, so lookups are unavailable until you add one. The request sends only the title, author or ISBN query text; the reply is public book metadata (title, author, description, cover). No account, listener or library data is sent. (2) Wikidata (query.wikidata.org): only when you open 'Series to complete'; the request sends only the series name, needs no key and no personal data; the reply lists the volumes of that series. Wikipedia links open in your browser only; the server makes no request for them. (3) Anonymous usage reporting is disabled in this package (USAGE_OPTOUT=1); if re-enabled it would send, once a day and after an update, the app version, that it runs in Docker, days running and a random per-install id to the author's server - never the server name, book titles or listener data. (4) Music Assistant and Home Assistant integrations are optional and off by default (no MA_TOKEN or Home Assistant token is set): enabling them lets those systems read the collection over the LAN. No analytics, telemetry or update checks otherwise.

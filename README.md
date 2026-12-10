# arangodb for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for arangodb 3.11.14,
packaged unmodified from the official upstream Docker image.
Official site: https://arangodb.com/
Help / documentation: https://github.com/arangodb/arangodb
Publisher: fe2131-art

## Package contents

The submitted package (`arangodb-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `arangodb-fe2131art.lang`, `arangodb-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no third-party API calls and sends no analytics or telemetry. Root-start exemption: the image has no service user and runs as root by default; the wrapper must start as root to generate the root password in the TOS data folder and chown the data and apps folders to uid 1000; it then drops privileges with setpriv and ArangoDB runs as the unprivileged uid 1000.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no third-party API calls and sends no analytics or telemetry.

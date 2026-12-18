# wishlist for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for wishlist 0.70.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/cmintey/wishlist
Help / documentation: https://github.com/cmintey/wishlist
Source repository: https://github.com/fe2131-art/tos-wishlist
Publisher: fe2131-art

## Package contents

The submitted package (`wishlist-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `wishlist-fe2131art.lang`, `wishlist-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-wishlist#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-wishlist (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: (1) Icons: every page loads the icon script from https://code.iconify.design and fetches icons from https://api.iconify.design. (2) Product data: creating a wish from a URL fetches that product page server-side (title, image, price) using metascraper; only the URL you enter is sent, and private/reserved IP addresses are blocked. (3) Images: an image URL you enter is fetched server-side and stored under uploads/ (same IP block). (4) Email invites and password reset via SMTP only when an admin configures an SMTP server; no mail is sent otherwise. (5) External login via OpenID Connect only when an admin configures an identity provider; off in this package. (6) No update checks and no telemetry. Public signup is on by default upstream; an admin can turn it off or make it invite-only. This package is not affiliated with or endorsed by the Wishlist project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: (1) Icons: every page loads the icon script from https://code.iconify.design and fetches icons from https://api.iconify.design. (2) Product data: creating a wish from a URL fetches that product page server-side (title, image, price) using metascraper; only the URL you enter is sent, and private/reserved IP addresses are blocked. (3) Images: an image URL you enter is fetched server-side and stored under uploads/ (same IP block). (4) Email invites and password reset via SMTP only when an admin configures an SMTP server; no mail is sent otherwise. (5) External login via OpenID Connect only when an admin configures an identity provider; off in this package. (6) No update checks and no telemetry. Public signup is on by default upstream; an admin can turn it off or make it invite-only. This package is not affiliated with or endorsed by the Wishlist project.

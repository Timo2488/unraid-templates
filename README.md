# Unraid Community Apps · Timo2488

[![Hoerspielbox](https://raw.githubusercontent.com/Timo2488/Hoerspielbox/main/icon.png)](https://github.com/Timo2488/Hoerspielbox)

## Hoerspielbox

A web player for children using Audiobookshelf, with a German or English interface. Browse covers, group stories by series, author or folder, save favorites, use the sleep timer and optionally level loud playback. Requires a running Audiobookshelf server.

[Project](https://github.com/Timo2488/Hoerspielbox) · [Support](https://github.com/Timo2488/Hoerspielbox/issues) · [Docker template](templates/hoerspielbox.xml) · [Konfiguration auf Deutsch](KONFIGURATION.md)

### Setup

1. Use a separate Audiobookshelf account limited to the intended children's content. Set its server URL and API key in the installation form. The URL must be reachable from the container.
2. Select a dedicated appdata directory. The entrypoint adjusts file ownership and then runs the server as the configured user. Do not mount your media collection under /data.
3. Open the WebUI on the configured host port (default 3080). Keep the player on a trusted network. Use advanced settings for star effects, sleep screen, refresh, IDs and logging.

Never post your configured user XML or API key in an issue. The template masks the key visually but does not encrypt it.

### Maintainer

The template targets a public GHCR image. See [publication checklist](VEROEFFENTLICHEN.md) before submission. The application code, screenshots and icon are maintained in the linked application repository. The MIT license here covers the template repository.

## License

The Unraid templates, metadata and documentation contained in this
repository are licensed under the [MIT License](LICENSE).

This license does not extend to the applications, container images,
source code, logos, icons or screenshots referenced by these templates.

### Hoerspielbox

Hoerspielbox is licensed separately under the
[Hoerspielbox License (HBL) v1.0](https://github.com/Timo2488/Hoerspielbox/blob/main/LICENSE).

Private and non-commercial use is permitted.
Commercial use requires prior written permission from the copyright holder.

Third-party components remain subject to their respective licenses.

Copyright © 2026 Timo Heinsohn

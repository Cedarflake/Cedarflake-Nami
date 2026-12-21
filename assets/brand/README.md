# Brand assets

This directory is the source of truth for checked-in Nami brand images.

| Source | Responsibility |
| --- | --- |
| `wordmark.webp` | General Nami wordmark used by the repository README |
| `favicon.webp` | WebUI header and documentation homepage image, and source for generated site icons |
| `individuation.webp` | Default center image in QR code previews and exported PNGs |

## Display permissions

The [Cedarflake brand guidelines v1.0](https://github.com/Cedarflake/Cedarflake/blob/ff0aa7b7bb849ece234bc01c0053e305efec5229/BRANDING.md) cover these three designs and the site icons generated from them. The rights holders retain ownership of the artwork. Existing rights under applicable law or other licenses are preserved.

### Self-hosted instances and QR codes

You may keep Nami's built-in wordmark and icons when you run your own instance.
You may also save, print and share the QR codes Nami generates with the default
center image. Do not imply that Cedarflake operates your instance or endorses
the linked destination. This permission does not extend to using the image as
the logo of another service.

## Updating the assets

Replace a source file without changing its filename, then run these commands from the repository root:

```bash
pnpm assets:sync
pnpm assets:check
```

The sync command copies browser assets into the WebUI and documentation public directories and generates the Runtime favicon module. Generated destinations must not be edited directly.

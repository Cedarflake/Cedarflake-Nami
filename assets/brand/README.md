# Brand assets

This directory is the source of truth for checked-in Nami brand images.

| Source | Responsibility |
| --- | --- |
| `wordmark.webp` | General Nami wordmark used by the repository README |
| `favicon.webp` | WebUI header and documentation homepage image, and source for generated site icons |
| `individuation.webp` | Default center image in QR code previews and exported PNGs |

## Display permissions

The [Cedarflake brand and media guidelines v1.1](https://github.com/Cedarflake/Cedarflake/blob/2570cf86bc26c2162460a3a6864219aea6edb276/BRANDING.md) cover these three designs and their generated site icons. The rights holders retain ownership. Existing rights under applicable law or other licenses are preserved.

You can share your own Nami screenshots and recordings for reviews, tutorials and other covered uses. Check for private destinations, access tokens and personal data before posting. This permission covers only the interface elements Cedarflake can license. No official Nami screenshots or demos are listed for reuse.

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

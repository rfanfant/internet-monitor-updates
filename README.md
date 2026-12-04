# Internet monitor: update files

These files are fetched by the internet monitor units themselves. Each unit
reads the `manifest.json` of its own product, and installs the image named in
it when that image is newer than the one it runs.

| Folder | For |
| --- | --- |
| `imc/` | units with no screen |
| `imx/` | units with a screen |
| `bench/` | test boards only |

Nothing here is meant to be downloaded or used by hand.

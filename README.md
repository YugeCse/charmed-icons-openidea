# Charmed Icons for OpenIDEA

A port of [Charmed Icons](https://github.com/littensy/charmed-icons) for OpenIDEA.

Original author: littensy. Original project version: 0.10.0. Original project license: MIT.
This port preserves the four icon variants and the source SVG artwork, and converts the VS Code file/folder associations to OpenIDEA's native `iconThemes` contribution format.

## Included themes

- Charmed (Base)
- Charmed Light
- Charmed Soft
- Charmed Warm

## Install

In OpenIDEA, open **Settings → Plugins → Install Plugin from Disk…** and select `charmed-icons-openidea.zip` (or the packaged plugin archive, depending on the IDE build).

If OpenIDEA's installer expects a folder, unzip the archive and select the `plugin.toml` package folder.

## Compatibility notes

OpenIDEA's current icon-theme schema supports file extensions, exact file names and folder names. The VS Code-only `languageIds`, Explorer-arrow setting, and independent expanded-folder associations do not have direct equivalents in the OpenIDEA icon-theme schema and are not represented as runtime settings here. Generic expanded-folder artwork is preserved.

See `LICENSE.md` for the original MIT license.

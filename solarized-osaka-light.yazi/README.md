# Solarized Osaka (light) for Yazi

A [Yazi](https://github.com/sxyazi/yazi) flavor built from the Yazi and Sublime extras of
[craftzdog/solarized-osaka.nvim](https://github.com/craftzdog/solarized-osaka.nvim).
Its dark sibling is `solarized-osaka-dark`.

![preview](preview.png)

> `preview.png` is a palette card drawn from `flavor.toml`, not a real screenshot.

## Install

Copy this directory to `~/.config/yazi/flavors/solarized-osaka-light.yazi`, then set the flavor in `~/.config/yazi/theme.toml`:

```toml
[flavor]
dark  = "solarized-osaka-dark"
light = "solarized-osaka-light"
```

Code previews use `tmtheme.xml` automatically, unless your own `theme.toml` sets `[mgr] syntect_theme`.

## Changes from the upstream extras

The upstream `extras/yazi/*.toml` files use the pre-v25 theme schema. Current Yazi (v26) rejects
their `[filetype]` rules, which select files with `name =` and not `url =`. This flavor keeps every
upstream color. It only moves keys to their current names:

| upstream | here |
|---|---|
| `[manager]` | `[mgr]` |
| `hovered` / `preview_hovered` | `[indicator] parent`, `current` / `preview` |
| `tab_active` / `tab_inactive` | `[tabs] active` / `inactive` |
| `[completion]` | `[cmp]` |
| `[confirm] content` | `[confirm] body` |
| `[help] on` / `run` | `[help] chord` / `action` |
| filetype `name = "…"` | filetype `url = "…"`, mime globs as in Yazi's preset |

`tab_width`, `[help] footer` and the old status separators no longer exist, so they were dropped.
Keys that are new since then (`[which] border`, `[help] border`, `[spot] tbl_col` / `tbl_cell`,
and the `vfs` and `dummy` file rules) use colors from the same palette.

## License

`flavor.toml` and `tmtheme.xml` are derived from solarized-osaka.nvim, licensed under the
Apache License 2.0 (see `LICENSE` and `LICENSE-tmtheme`).

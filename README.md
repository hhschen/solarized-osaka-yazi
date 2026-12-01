# solarized-osaka for Yazi

Two [Yazi](https://github.com/sxyazi/yazi) flavors (written for Yazi v26.9) built from
[craftzdog/solarized-osaka.nvim](https://github.com/craftzdog/solarized-osaka.nvim):

- `solarized-osaka-dark.yazi`
- `solarized-osaka-light.yazi`

## Install by copying

```sh
mkdir -p ~/.config/yazi/flavors
cp -r solarized-osaka-dark.yazi solarized-osaka-light.yazi ~/.config/yazi/flavors/
```

## Enable

`~/.config/yazi/theme.toml`:

```toml
[flavor]
dark  = "solarized-osaka-dark"
light = "solarized-osaka-light"
```

Yazi picks one of the two by checking whether the terminal background is dark or light.

> [!IMPORTANT]
> This flavor comes from [craftzdog/solarized-osaka.nvim](https://github.com/craftzdog/solarized-osaka.nvim).
> All credit and rights to the colorscheme belong to its original author. This repository only
> repackages it as a separate Yazi flavor so it is easier to install.

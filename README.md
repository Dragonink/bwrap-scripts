# `bwrap-steam`
`bwrap` wrapper for games launched with Steam

```sh
bwrap-steam [additional bwrap options...] <command to execute...>
```

## Usage
Set the _Launch Options_ of your game to:
```sh
bwrap-steam %command%
```

# `bwrap-umu`
`bwrap` wrapper for games launched with [UMU](https://github.com/Open-Wine-Components/umu-launcher)

```sh
bwrap-umu [additional bwrap options...] <command to execute...>
```

Environment variable | Description | Set by _Heroic_ | Set by _Faugus_
:-:|:--|:-:|:-:
`STEAM_COMPAT_INSTALL_PATH` | Path to the installation directory of the game | ⚠️ | ❌
`WINEPREFIX` | Path to the Wine prefix used by the game | ✅ | ✅
`PROTONPATH` | Path to the installation directory of Proton | ✅ | ✅

> [!WARNING]
> _Heroic_ sets `STEAM_COMPAT_INSTALL_PATH` only for games installed from a store, not for manually added games.
> _Faugus_ does not set it at all.
>
> For those games:
> if the installation directory of your game is outside the `WINEPREFIX`,
> then you need to manually set `STEAM_COMPAT_INSTALL_PATH`.

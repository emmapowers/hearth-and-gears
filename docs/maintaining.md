# Maintaining the pack

The pack is managed with [packwiz](https://packwiz.infra.link/)
(`go install github.com/packwiz/packwiz@latest`). Pushing to `main` publishes it
to GitHub Pages. Players sync on their next launch, and the server syncs on its
next restart, so restart the server after every push.

```bash
packwiz modrinth add <slug>   # add a mod
packwiz remove <name>         # remove a mod
packwiz update --all          # update everything that isn't pinned
packwiz refresh               # after editing any file by hand
```

After adding a mod, check `side` in its `mods/*.pw.toml`. Modrinth also misses
some required libraries, so start both a client and a server before pushing.

## Pinned mods

| Mod | Pinned to | Why | Unpin when |
| --- | --- | --- | --- |
| Sodium | 0.9.2 | 0.9.4 refuses to start with Iris 1.11.4 | Iris has a release after 1.11.4 |
| Serene Seasons | 26.1.2.0.4 | 0.6 to 0.8 crash the client on joining a world (endless loop in `hasPrecipitation`) | A later build fixes it |

## Settings that differ from the defaults

- `config/friendsandfoes.json`: hostile creatures and their structures are off, and glares don't grief.
- `config/easymagic-server.toml`: 10 bookshelves for top-level enchanting, and chiseled bookshelves count from any direction.
- `config/DistantHorizons.toml`: the mod's own updater is off, because packwiz handles updates. Generic rendering (distant clouds and beacon beams) is off, because with it on, Distant Horizons 3.5.0 stops rendering on macOS ([upstream issue](https://gitlab.com/distant-horizons-team/distant-horizons/-/issues/1375)).
- `config/defaultoptions/options.txt`: options for new installs. It names the resource pack files, so update it when a resource pack's filename changes.

## Prism instance

`instance/` becomes the zip that players import. A change there only reaches
people who import it again. When the Minecraft or Fabric version changes in
`pack.toml`, change `instance/mmc-pack.json` to match.

It sets `-XX:+UseZGC` because Java's default garbage collector causes stutter with
Distant Horizons.

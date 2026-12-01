# love-tools

CI/CD templates for [LÖVE](https://love2d.org) (Love2D/Lua) game
projects, in the same spirit as [tic80-tools](../tic80-tools).

- `example-makefile.make` — project Makefile: the shared targets
  (`build`, `run`, `check`, `web`, `clean`, see below) plus `love`, `export`,
  `binaries` (`binary-win-x64`, `binary-mac-universal`, `binary-linux-x64`)
  and `watch`.
- `.woodpecker.yaml` (written by New Game, not kept here) — a one-line
  marker (`platform: love`): the full pipeline (version → export → binaries → upload → publish) is served by the update server's Woodpecker
  configuration extension — preview it with
  `curl "https://teletypegames.org/build/config?platform=love"`.
- `example-tasks.json` — VS Code `.vscode/tasks.json`: `build` (the default
  build task, a syntax check), `love package` and `web` as `warpengine` tasks,
  and `run (LÖVE)` (`make run`, a local `love`).
- `hello/main.lua` — a minimal Hello World game (copied as `main.lua`).
- `example-claude.md` → `CLAUDE.md` and `example-assets-readme.md` → `assets_src/README.md`: a new game's graphics are `.aseprite` sources in `assets_src/` that WarpEngine Paint exports (`warpengine-paint`, the ttg plugin's `we-game-graphics` skill); never hand-written graphics data
- `warp-template.json` — what the WarpEngine Toolbox's *New Game*
  copies from this repo ("Start from the template only"): the
  Makefile, the VS Code tasks and the Hello World. The toolbox writes
  `.woodpecker.yaml`, `we.metadata.json`, `README.md` and `.gitignore`
  itself, so the new project builds and shows "Hello World" as is.

## Dev container

`warp-template.json` has a `devcontainer` key that the WarpEngine Toolbox reads
(an older toolbox ignores it): a new project gets `.devcontainer/` from
`example-devcontainer.json` and `example-devcontainer.Dockerfile` — the CI
builder image the host names (`{builderImage}`) plus git and a `dev` user —
so a computer with only Docker builds with the same toolchain as the pipeline.
The tasks of `example-devcontainer-tasks.json` are merged into
`.vscode/tasks.json`: `dev image` builds the container image, `play` builds the
game and plays it in the host's web runtime. The `play` task builds `make web` (love.js) in the container and plays `dist/web` in the Play panel. The LÖVE window does not open in the container: `run (LÖVE)` builds there and runs `make run` (a local `love`).
The container editor gets its extensions from `example-devcontainer.json`: the WarpEngine Toolbox, Makefile Tools (its configure prompts off; the Toolbox tasks build) and the Lua language server (`sumneko.lua`, `love` as a known global). It also mounts the computer's Docker socket, with the Docker CLI in the image and `dev` in the socket's group, so the Toolbox lists, starts and restarts the local engine's containers from inside the container.
For an existing game repo, *WarpEngine: Add Dev Container* adds it and merges
the tasks, keeping yours.

## Makefile contract

The Makefile has the targets every WarpEngine template shares: `build`, `run`, `check` (local checks; the CI runs only the checks the marker turns on),
`clean`, `web` (love.js in `dist/web`, which Play plays). `warp-engine check makefile` of the
[WarpEngine CLI](https://wiki.teletypegames.org/godoc/warp-engine-cli/latest/cmd/warp-engine/)
checks a project against it. `check` is `luac -p` on every `.lua` file.

## Usage in a game repo

1. Copy `example-makefile.make` to `Makefile` and set `PROJECT`
   (the package is built as `dist/$(PROJECT).love`).
2. Create `.woodpecker.yaml` with the line `platform: love` (a one-line marker — the
   pipeline itself is served by the update server; add `name:` when the
   software name differs from the repo name) and add the
   `application_token` secret in Woodpecker (an ApplicationToken with
   the `update` + `upload` scopes, created in the admin).
3. Copy `example-tasks.json` to `.vscode/tasks.json`.

The served pipeline uploads `$(PROJECT)-$(VERSION).love.zip`,
`$(PROJECT)-$(VERSION).html.zip`, the versioned `.metadata.json` and
the fused binary zips (`-win-x64.zip`, `-mac-universal.zip`,
`-linux-x64.zip`) via `/build/upload`, then triggers `/build/publish`
with `platform=love`. The API's `BinaryAttachment` concern picks up
the `<name>-<version>-<slug>.zip` files automatically and registers
them as `win_x64` / `mac_universal` / `linux_x64` release assets.

## Native (fused) binaries

`make binaries VERSION=x.y` builds desktop packages from the official
LÖVE $(LOVE_VERSION) release artifacts — no compilation involved:

- **win-x64** — `love.exe` + the `.love` concatenated (the standard
  LÖVE fusing mechanism), zipped together with the dlls.
- **mac-universal** — the `.love` dropped into the official
  `love.app` (a universal x86_64+arm64 bundle), `Info.plist` patched
  to the project name/identifier. Unsigned — Gatekeeper will warn on
  first launch.
- **linux-x64** — the official AppImage taken apart, the `.love`
  fused into `bin/love`, then reassembled. The AppImage runtime is
  glibc-linked and cannot be executed on alpine, so the Makefile
  computes the squashfs offset with `readelf` and repacks with
  `mksquashfs` instead of running `--appimage-extract`.

## Builder image

`builder.Dockerfile` bakes the pipeline's export-step dependencies
(zip/unzip/curl/make + `luac` for the syntax check, squashfs-tools +
binutils for the AppImage fusing) into
`git.teletypegames.org/build/love-builder`, and pre-fetches love.js to
`/opt/lovejs.zip` plus the official LÖVE dist files to
`/opt/love-dist/` — the Makefile uses the cached copies when present
and only falls back to downloading from GitHub outside the image:

It is the base of the dev container too, so it is built for amd64 (the CI
runner) and arm64 (Apple Silicon); both get the same packages:

```sh
docker buildx build --platform linux/amd64,linux/arm64 -f builder.Dockerfile \
  -t git.teletypegames.org/build/love-builder:latest --push .
```

Rebuild the image to pick up a newer love.js snapshot or LÖVE
release (bump `LOVE_VERSION` in the Dockerfile and the Makefile
together).

Detailed documentation lives on the wiki: `/development/love`.

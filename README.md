# localbuilder

Builds `local.tar.gz`, a tarball of command line tools, desktop apps and systemd
user units that unpacks to `~/local`. Paths are hardcoded to `/home/aidanhs`.

## Usage

- `make` - build `local.tar.gz` (needs docker)
- `make install` - build, then replace `~/local`. Doesn't touch systemd units
- `make deploy` - build, then upload to aidanhs.com
- `boxtool upd` - download the deployed tarball, replace `~/local`, update
  dotfiles and register the systemd units
- `boxtool updfrom <tar>` - as above, from a local tarball

All the install methods **delete `~/local` first**.

`boxtool` doesn't restart units that are already running, so to pick up new
versions: `systemctl --user restart syncthing bgproc`

## Layout

- `Dockerfile` - tool versions and how each is fetched or built
- `scripts/boxtool` - installer/updater, shipped in the tarball
- `systemd/` - my units (the syncthing unit comes from its release tarball)
- `fuse-overlayfs` - prebuilt static binary. To rebuild, delete it and run
  `make fuse-overlayfs` (uses `fuse-overlayfs-repo` and `fuse-overlayfs.patch`)
- `pkg2appimage.patch` - fixes for building the meld appimage

## Updating tools

Bump `VSN` and the date comment for each tool in the `Dockerfile`. Run the
results as well as building them, since a binary can build into the image fine but
not start on the host (e.g. keepassxc 2.8.0 needs glibc 2.38+, so ubuntu 24.04).

## TODO

- [ ] Notify when there is an update to `local.tar.gz`
- [ ] Notify when systemd units have failed

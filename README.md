# craft-update

Install and update the [ArtCraft](https://getartcraft.com/) Crafting Apps on Linux, with launcher
icons. Apps come from their official release builds, or are built from source when you prefer that
or no release build fits your machine. You run updates when you want and can watch them live.

![craft-update --watch: a table of the apps with when each was last updated and whether a new version is waiting, and a live progress bar while PdfCraft and PhotoCraft build](docs/watch-preview.svg)

The Crafting Apps are open-source, native desktop apps written in Rust. New releases come out
often, and new changes land almost every day. `craft-update` checks each app, updates only the ones
that changed, and installs them for your user with their menu entries, icons and file types. It
needs no root access.

> **Unofficial.** This is a small community script. It is not made by or affiliated with ArtCraft
> or the Crafting Apps team. For the apps themselves, see
> [getartcraft.com/apps](https://getartcraft.com/apps), the
> [storytold GitHub organization](https://github.com/storytold), or the
> [ArtCraft Discord](https://discord.gg/artcraft).

## The Crafting Apps

| App | What it is |
|---|---|
| [PdfCraft](https://github.com/storytold/pdfcraft) | PDF reader and workbench (Acrobat-style) |
| [WordCraft](https://github.com/storytold/wordcraft) | Word processor (Word-style) |
| [GridCraft](https://github.com/storytold/gridcraft) | Spreadsheet (Excel-style) |
| [DeckCraft](https://github.com/storytold/deckcraft) | Presentations (PowerPoint-style) |
| [PhotoCraft](https://github.com/storytold/photocraft) | Image editor (Photoshop-style) |
| [LightCraft](https://github.com/storytold/lightcraft) | Photo library and editing (Lightroom-style) |
| [VectorCraft](https://github.com/storytold/vectorcraft) | Vector graphics (Illustrator-style) |
| [DesignCraft](https://github.com/storytold/designcraft) | Page layout (InDesign-style) |
| [CADCraft](https://github.com/storytold/cadcraft) | Drafting (AutoCAD-style) |
| [SoundCraft](https://github.com/storytold/soundcraft) | Audio editing and mixing (Pro Tools-style) |
| [FilmCraft](https://github.com/storytold/filmcraft) | Video editing (Premiere Pro-style) |
| [EffectCraft](https://github.com/storytold/effectcraft) | Motion graphics and compositing (After Effects-style) |

`craft-update` has been used with PdfCraft, PhotoCraft, DeckCraft, SoundCraft, FilmCraft, WordCraft
and GridCraft on Fedora 44 with GNOME. The other apps use the same repo layout, so they should
work too, but they haven't been tested yet.

## What it does

For each app in your list, `craft-update`:

1. Looks up the app's latest release on GitHub (`github.com/storytold/<app>/releases/latest`).
2. Skips the app if that version is already installed.
3. Downloads the release tarball for your machine and checks it: its SHA-256 must match the
   release's `SHA256SUMS.txt`, and that file must be signed by the ArtCraft release key.
4. Unpacks it into `~/.local/share/craft-update/<app>`, links its programs into `~/.local/bin`
   (the app and, where the release has one, its command-line tool such as `pdfcraft-cli`), and
   installs the app's `.desktop` file, MIME types and icons into `~/.local/share`, so the app shows
   up in your launcher.

Nothing is compiled, so an update takes about as long as the download.

When an app has no release build for your machine, or its line in the app list says `@source`,
`craft-update` builds it from source instead:

1. Clones `github.com/storytold/<app>` into `~/git/<app>` if it isn't there, or pulls the latest
   `main` (fast-forward only).
2. Skips the build if the commit hasn't changed since the last successful build.
3. Runs `cargo build --release --locked -p <app>` at low CPU priority.
4. Links the binary into `~/.local/bin` and installs the launcher files, as above.

If an update fails, the app you already have keeps working, and the next run tries again.

## Requirements

- `curl`, `tar` and `sha256sum`, which nearly every distribution has. With `gpg` installed, the
  release signature is checked too; without it, only the checksum is.
- `~/.local/bin` on your `PATH`.
- Release builds exist for x86_64, aarch64 and riscv64 and need glibc 2.35 or newer (Ubuntu 22.04+,
  Debian 12+, Fedora 36+; glibc 2.39 on riscv64). An installed app takes 100–350 MB.

Building from source also needs:

- `git` and a Rust toolchain (`cargo`). Your distribution's Rust packages work.
- The usual build headers for desktop apps. SoundCraft and FilmCraft also need ALSA:
  - Fedora: `sudo dnf install gcc pkgconf-pkg-config gtk3-devel alsa-lib-devel`
  - Debian/Ubuntu: `sudo apt install build-essential pkg-config libgtk-3-dev libasound2-dev`
- Disk space: each app's build folder (`~/git/<app>/target`) takes a couple of GB. A build takes a
  few minutes per app.

## Install

```sh
git clone https://github.com/fqazzazee/craft-update ~/git/craft-update
~/git/craft-update/install.sh
craft-update
```

`install.sh` links `craft-update` into `~/.local/bin`. Nothing runs in the background unless you
ask for it with `./install.sh --timer` (see [Optional daily updates](#optional-daily-updates)).
`./install.sh --uninstall` removes the link and the timer. Your apps and their repos are never
deleted.

The first `craft-update` run downloads and installs every app in the list.

## Usage

```sh
craft-update                    # update every app that has a new version
craft-update photocraft         # update just these apps
craft-update --force            # reinstall or rebuild even if nothing changed
craft-update --list             # show each app's installed version and whether a newer one is out
craft-update --watch            # dashboard: last update and new versions per app, live progress
```

### Watching an update

`craft-update --watch` shows a dashboard of your apps (the preview at the top of this page is a
real recording):

- **INSTALLED** is the release you have (`v0.23.2`), or the commit for an app built from source.
- **LAST UPDATED** is when each app was last installed.
- **NEW VERSION** checks GitHub each time you open the dashboard. It names the release that is
  waiting. For an app built from source, it shows the number of new commits when your copy of the
  repo already has them, and "update available" when it doesn't yet.
- While an update is running, the dashboard stays on screen and redraws every second, with a
  progress bar for the app being downloaded or built. It works from any terminal, and exits when
  the update finishes. Ctrl-C stops watching, not the update.
- With no update running, it prints the table once, including how the last run went.

The run's full output, including cargo's own messages for source builds, is in
`~/.local/state/craft-update/last-run.log`.

Only one update runs at a time. Starting a second one tells you to use `--watch` instead.

## Choosing apps

The app list is `~/.config/craft-update/apps`. It's created on the first run. Put one app per line,
optionally followed by options:

```
pdfcraft
gridcraft @x11
photocraft @source --features heif
```

- To add an app, add its repo name and run `craft-update`. It's downloaded and installed for you.
- To stop updating an app, delete its line. Nothing is uninstalled.
- `@source` builds the app from source instead of installing its release. See below.
- `@x11` is explained under [known issues](#gnome-on-fedora-known-issues-and-workarounds).
- Anything else on the line is passed to `cargo build` when the app is built from source, and
  ignored otherwise. `--features heif` matches PhotoCraft's official builds, which can open
  HEIC/HEIF photos.

## Releases or source

By default each app follows its **releases**: the versions the Crafting Apps team publishes, as the
same builds you would download from GitHub. Nothing is compiled, and you need no Rust toolchain.

Add `@source` to an app's line to follow its **`main` branch** instead. You get each change the
day it lands, a few days or weeks before it reaches a release, at the cost of compiling the app
yourself.

You can switch an app either way by editing its line and running `craft-update <app>`:

- From source to a release: the release replaces your build. If your build was newer than the
  latest release, this moves the app back to that release. The app's `~/git/<app>` folder is no
  longer used, and you can delete it to get its disk space back.
- From a release to source: the app is built, and the release copy in
  `~/.local/share/craft-update/<app>` is removed.

Apps you installed with an earlier `craft-update`, which always built from source, switch to
releases on the next run unless you add `@source`.

## Optional daily updates

Off by default. `./install.sh --timer` installs a systemd user timer
(`systemd/craft-update.timer`) that runs `craft-update` in the background once a day around 12:30
local time. `craft-update --watch` follows those runs too.
If your computer is off then, it runs the next time you log in. When something was updated or failed,
you get a desktop notification.

```sh
systemctl --user list-timers craft-update.timer     # when it runs next
journalctl --user -u craft-update.service           # what the last runs did
./install.sh --uninstall && ./install.sh             # turn it off again
```

To change the time, edit `OnCalendar=` in `~/.config/systemd/user/craft-update.timer`, then run
`systemctl --user daemon-reload`.

## GNOME on Fedora: known issues and workarounds

These come from how the apps are built today, and are reported upstream.

**Title bar doesn't match GNOME.** On GNOME Wayland, the apps draw a plain title bar that ignores
your theme and dark mode. Add `@x11` after an app's name in the app list, and its launcher starts the
app through Xwayland instead. GNOME then draws its normal title bar. Remove `@x11` and run
`craft-update <app>` to switch back; nothing is downloaded or rebuilt. PhotoCraft draws its own
title bar, so it doesn't need this. Reported in
[gridcraft#54](https://github.com/storytold/gridcraft/issues/54),
[pdfcraft#553](https://github.com/storytold/pdfcraft/issues/553),
[deckcraft#26](https://github.com/storytold/deckcraft/issues/26),
[filmcraft#433](https://github.com/storytold/filmcraft/issues/433),
[wordcraft#78](https://github.com/storytold/wordcraft/issues/78) and
[soundcraft#45](https://github.com/storytold/soundcraft/issues/45).

**Symbols show as empty boxes.** GridCraft and SoundCraft look for system fonts only in
Debian/Arch folders, so on Fedora they fall back to built-in fonts that lack arrows, check marks and
similar symbols. Install DejaVu Sans and link it where the apps look:

```sh
sudo dnf install dejavu-sans-fonts
sudo mkdir -p /usr/local/share/fonts
sudo ln -sfn /usr/share/fonts/dejavu-sans-fonts /usr/local/share/fonts/dejavu
```

The link makes DejaVu Sans appear twice in font pickers. To hide the copy, save this as
`~/.config/fontconfig/conf.d/90-craft-dejavu-link.conf`:

```xml
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
<fontconfig>
  <selectfont>
    <rejectfont>
      <glob>/usr/local/share/fonts/dejavu/*</glob>
    </rejectfont>
  </selectfont>
</fontconfig>
```

PdfCraft only needs the `dejavu-sans-fonts` package. Reported in
[gridcraft#54](https://github.com/storytold/gridcraft/issues/54) and
[soundcraft#45](https://github.com/storytold/soundcraft/issues/45).

## Settings

| Variable | Default | Meaning |
|---|---|---|
| `CRAFT_SRC_DIR` | `~/git` | Where the repos of apps built from source live |
| `CRAFT_UPDATE_NOTIFY` | unset (set by the timer) | Send a desktop notification after a run |

## Support

If it saved you some time installing the Crafting Apps, you can [buy me a coffee ☕](https://buymeacoffee.com/fqazzazee).

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or [MIT license](LICENSE-MIT)
at your option, the same as the Crafting Apps.

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in
this project by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without
any additional terms or conditions.

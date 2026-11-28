+++
title = "Download"
description = "DSlot's card image for the Anbernic RG DS+, how to check it, the release notes, licences and source."
+++

{% set r = config.extra.release %}
{% set nib = config.extra.nibos_site %}
{% if not r.published %}
> [!NOTE]
> DSlot {{ r.version }} isn't published yet.
{% endif %}

## DSlot {{ r.version }}

The first beta of DSlot 1.0, released {{ r.date }}: a Home page across every console, artwork
DSlot fetches itself, games over Wi-Fi and the USB cable, and a much faster start. The betas
from here to 1.0.0 bring fixes. For the **Anbernic RG DS+** only. The image is a whole card: DSlot,
its emulators and [nibOS]({{ nib }}/), the streamlined Arch Linux they are based on. Write it to a microSD card
of 16 GB or more with Raspberry Pi Imager or `dd`, or with balenaEtcher once it is unpacked:
[Installing](@/manual/install.md) has every step. A DS+ already running DSlot (0.1.0-alpha1 or
later) can take it as an [update](@/manual/updates.md) instead of a new card.

{{ <release_images release={r} /> }}

Every file of the release, with the release notes, is on its
[GitHub release page]({{ r.url }}). Looking for the system without the game shelf, a Linux
console on the DS+? That is [nibOS]({{ nib }}/download/).

## Checking the download

**`SHA256SUMS`** lists the SHA-256 checksum of every file in the release. Download it beside
your image, then, in that folder:

```sh
sha256sum -c SHA256SUMS --ignore-missing          # Linux
shasum -a 256 -c SHA256SUMS --ignore-missing      # macOS
```

Each file you have should say `OK`. On Windows, `Get-FileHash <file>` in PowerShell prints the
checksum to compare with the cards above. A file that doesn't match: download it again, and
don't write it.

**Signatures.** Releases are signed with the update key, a
[minisign](https://jedisct1.github.io/minisign/) Ed25519 key with key ID
**{{ r.key_id }}**:

```
untrusted comment: minisign public key {{ r.key_id }}
{{ r.public_key }}
```

The same key is in every image (`/usr/lib/nibos/update.pub`) and in the nibOS repository
([`hw/files/usr/lib/nibos/update.pub`](https://github.com/abradburne/nibos/blob/{{ r.tag }}/hw/files/usr/lib/nibos/update.pub)).
What is signed is the image's **update manifest**, which lists the checksum of the update
payload and of every 16 MiB piece of it. A device takes an update only if that signature checks
out. To check a manifest yourself:

```sh
minisign -Vm nibos-{{ r.version }}-rgds-dslot.manifest.json -P {{ r.public_key }}
```

The `.manifest.json`, `.manifest.json.minisig` and `.slot` files are what a device's updater
downloads, and keep their `nibos-…-rgds-dslot` names so that every DS+ already out there finds
them; to write a card, use the `.img.xz`.

## What's in it

- **DSlot 0.7.1**, the game shelf, and the emulators: DSperate (DS, GBA), GBA DS (GBA games
  with a second screen), inkdot (Game Boy, Game Boy Color), nibcase 0.3.2 with its emulator cores (SNES, NES, Famicom Disk System, Mega
  Drive, Mega-CD, 32X, Pico, Master System, SG-1000, Game Gear, PC Engine and PC Engine CD,
  PlayStation, PSP, Arcade, Atari Lynx, Neo Geo Pocket, WonderSwan, Game & Watch), inktick (Game & Watch, a preview), and PortMaster
  support (PortMaster itself downloads on first use).
- **[nibOS]({{ nib }}/) {{ r.version }}**, the streamlined Arch Linux for the device that DSlot
  is based on.
- **Not in it**: games and BIOS files. Bring your own.

## Release notes

What changed since 0.1.0-beta4:

- **Home** (DSlot 1.0.0-beta1): a page with every console's games together, by Recent,
  Favourites, Rating or Name. The same four choices are on every console's page.
- **Artwork DSlot fetches itself** (Game, Console and System → Artwork): boxes, cart labels
  and discs for the games on your cards, in the background, from Libretro Thumbnails, GameTDB,
  art.slot-cfw.fyi and LaunchBox's games database.
- **Receive games over Wi-Fi** (Network → Receive games): games sent from a phone or computer
  with LocalSend land in the right console's folder. Off until you turn it on.
- **Copy games over the USB cable**: hold Menu and plug a computer into the port marked USB,
  and the cards appear on the computer as drives. Eject or unplug to return. Checked with a
  Mac; Windows is still to be checked.
- **Grid sizes** from Small to Extra large, **discs that spin** as a game starts, and
  "Starting…" or "Resuming…" with the game's name as it goes in.
- **A much faster start and power-off.**
- **Faster DS and PSP games**: DSperate's high-resolution 3D is drawn in one pass; PPSSPP and
  the other GPU-drawn cores are built for the DS+'s CPU; PSP sound no longer crackles when
  frames are skipped.
- **"Saving your place…"** on the top screen as any game saves on the way out.
- **Linux 7.3.6** and **Mesa 26.3.1**; sleep and power-off are more reliable.

[0.1.0-beta4](https://github.com/abradburne/nibos/releases/tag/v0.1.0-beta4) brought GBA DS
([GBA DS](@/manual/games.md#gba-ds)), screen looks for DS, GBA and Game Boy games
([Screen looks](@/manual/games.md#screen-looks)), and a low-battery warning with a safe
power-off.

[0.1.0-beta3](https://github.com/abradburne/nibos/releases/tag/v0.1.0-beta3) brought:

- **Folders of games** (DSlot 0.7.1): folders in a console's folder show on the shelf; A opens
  one, B comes back out. `_hidden` folders stay off the shelf, and a leading `_` isn't shown.
- **Start a game fresh**: Select + A starts from boot; the resume point is set aside, not
  deleted. B no longer starts a game.
- **System → Help**: what's new in this release, and short topics on the controls, the menu,
  saves, sleep and charging, Wi-Fi, adding games and the console.
- **nibcase 0.3.2**: a BIOS named `SCPH-5501.BIN` is found; Clear resume state works for every
  nibcase core; PlayStation playlists that name discs from the card's root play.
- **The power key starts the DS+ after a power-off**, and asleep too long it really powers off.

[0.1.0-beta2](https://github.com/abradburne/nibos/releases/tag/v0.1.0-beta2) brought the PSP,
Arcade, Mega-CD, 32X and Pico, and the volume and brightness on screen.
[0.1.0-beta1](https://github.com/abradburne/nibos/releases/tag/v0.1.0-beta1)'s notes are on its
release page: RetroAchievements on seven more systems, DSlot 0.5.0's menu sections, power off
when asleep, deep sleep at 49 mA, and the Mega Drive's buttons as its pad.
The alphas' notes are on their release pages (they were published as nibOS's):
[0.1.0-alpha6](https://github.com/abradburne/nibos/releases/tag/v0.1.0-alpha6),
[0.1.0-alpha5](https://github.com/abradburne/nibos/releases/tag/v0.1.0-alpha5),
[0.1.0-alpha4](https://github.com/abradburne/nibos/releases/tag/v0.1.0-alpha4),
[0.1.0-alpha3](https://github.com/abradburne/nibos/releases/tag/v0.1.0-alpha3),
[0.1.0-alpha2](https://github.com/abradburne/nibos/releases/tag/v0.1.0-alpha2),
[0.1.0-alpha1](https://github.com/abradburne/nibos/releases/tag/v0.1.0-alpha1).

What isn't finished: [Known issues](@/manual/known-issues.md). Every change, day by day:
nibOS's [changelog](https://github.com/abradburne/nibos/blob/{{ r.tag }}/CHANGELOG.md), which
covers the whole image.

## Licences and source

The image carries, on its NIBOS partition:

- `NOTICE`: every component, its version and licence; the non-free firmware named as such;
  the written source offer.
- `packages.txt`: every Arch Linux ARM package in the image, with its version and licence.
- `licenses/`: the licence texts that no package installs.

nibOS's own code is under the GNU GPL, version 3 or later; nibkit and the emulators written for
nibOS are MIT or Apache-2.0 ([Licences](@/licences.md)). Three emulator cores, **Snes9x**,
**FinalBurn Neo** and **PicoDrive**, have non-commercial licences: the DSlot image may not be
sold, or included in anything sold.

**Source code.** The complete corresponding source for the GPL and LGPL software in this
image, and for at least three years after this release was last offered:

| Part | Source |
|---|---|
| nibOS: kernel and U-Boot patches, device tree, hardware layer, tools | [abradburne/nibos](https://github.com/abradburne/nibos/tree/{{ r.tag }}) at `{{ r.tag }}` |
| DSlot | [abradburne/DSlot](https://github.com/abradburne/DSlot/tree/v1.0.0-beta1) at `v1.0.0-beta1` (`00bc80b`) |
| DSperate | [abradburne/DSperate](https://github.com/abradburne/DSperate/tree/340bc241) at `340bc241` |
| GBA DS | [abradburne/gba-ds](https://github.com/abradburne/gba-ds/tree/266b349) at `266b349` (nibOS's fork of GBA DS 1.5), built with [mGBA](https://github.com/mgba-emu/mgba/tree/143adf5aa2a60c6036810b0cd72445e13d74b0e6) at `143adf5` |
| inkdot | [abradburne/inkdot](https://github.com/abradburne/inkdot/tree/c2d7452) at `c2d7452` |
| nibcase | [abradburne/nibcase](https://github.com/abradburne/nibcase/tree/3527174) at `3527174` |
| inktick | [abradburne/inktick](https://github.com/abradburne/inktick/tree/8a239d8) at `8a239d8` |
| nibkit | [abradburne/nibkit](https://github.com/abradburne/nibkit), at the tags the projects pin: `v0.5.0` (DSlot), `v0.4.1` (nibcase, inkdot), `v0.6.1` (inktick, and DSperate's and GBA DS's menu) |
| Arch Linux ARM packages | Arch Linux ARM's and Arch Linux's own source for each package, at the version in `packages.txt`; a copy on request, in nibOS's [issues](https://github.com/abradburne/nibos/issues) |
| The libretro cores | Each core's PKGBUILD in nibcase's [`packaging/cores/`](https://github.com/abradburne/nibcase/tree/3527174/packaging/cores), which names the upstream commit it builds |

The kernel is mainline Linux 7.3.6 (`1a03888`) with the patches in nibOS's `kernel/`,
`socs/rk3568/kernel/` and `boards/rg-ds-plus/kernel/`; U-Boot is v2026.10 with the patches in
`uboot/`, `socs/rk3568/uboot/` and `boards/rg-ds-plus/uboot/`.

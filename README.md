# Change Yab App Icon

**English** | [中文](README.zh-CN.md)

A collection of commands that change the Yab app icon on macOS — including icons that aren't unlocked by default.

## Icons at a glance

Click an icon to jump to its command.

<p align="center">
  <a href="#prismatic-frost" title="Prismatic Frost"><img src="docs/icons/01-prismatic-frost.png" width="44" alt="Prismatic Frost"></a>
  <a href="#liquid-mercury" title="Liquid Mercury"><img src="docs/icons/02-liquid-mercury.png" width="44" alt="Liquid Mercury"></a>
  <a href="#prism-spectral" title="Prism Spectral"><img src="docs/icons/04-prism-spectral.png" width="44" alt="Prism Spectral"></a>
  <a href="#ember" title="Ember"><img src="docs/icons/06-ember.png" width="44" alt="Ember"></a>
  <a href="#flat" title="Flat"><img src="docs/icons/07-flat.png" width="44" alt="Flat"></a>
  <a href="#watercolor-glass" title="Watercolor Glass"><img src="docs/icons/08-watercolor-glass.png" width="44" alt="Watercolor Glass"></a>
  <a href="#wax-seal" title="Wax Seal"><img src="docs/icons/11-wax-seal.png" width="44" alt="Wax Seal"></a>
  <a href="#friendship-bracelet" title="Friendship Bracelet"><img src="docs/icons/12-friendship-bracelet.png" width="44" alt="Friendship Bracelet"></a>
  <a href="#golden-ticket" title="Golden Ticket"><img src="docs/icons/13-golden-ticket.png" width="44" alt="Golden Ticket"></a>
  <a href="#yearbook" title="Yearbook"><img src="docs/icons/14-yearbook.png" width="44" alt="Yearbook"></a>
  <a href="#arcade" title="Arcade"><img src="docs/icons/15-arcade.png" width="44" alt="Arcade"></a>
  <a href="#halloween-pumpkin" title="Pumpkin"><img src="docs/icons/16-halloween-pumpkin.png" width="44" alt="Pumpkin"></a>
  <a href="#halloween-ghost" title="Ghost"><img src="docs/icons/17-halloween-ghost.png" width="44" alt="Ghost"></a>
  <a href="#halloween-mummy" title="Mummy"><img src="docs/icons/18-halloween-mummy.png" width="44" alt="Mummy"></a>
  <a href="#halloween-witch" title="Witch"><img src="docs/icons/19-halloween-witch.png" width="44" alt="Witch"></a>
  <a href="#first-edition" title="First Edition"><img src="docs/icons/20-first-edition.png" width="44" alt="First Edition"></a>
</p>

`90-charm-ground` isn't listed — it can't be changed this way, see [Notes](#notes).

## Requirements

Each one-liner is four shell commands chained with `;`. On macOS all four ship with the system — nothing to install:

| Command | Path on macOS |
|---------|---------------|
| `killall` | `/usr/bin/killall` |
| `sleep` | `/bin/sleep` |
| `defaults` | `/usr/bin/defaults` |
| `open` | `/usr/bin/open` |

Check them:

```sh
command -v killall sleep defaults open
```

The steps are joined with `;`, so a missing command does not stop the rest — the one-liner just ends up doing the wrong thing:

- no `killall` — Yab never quits, so `open -a Yab` only brings the running window forward and the icon stays as it was
- no `defaults` — nothing is written to preferences, the icon stays as it was
- no `open` — Yab stays quit until you launch it yourself

`defaults` and `open` are macOS-only. On Linux or in a plain Windows shell these one-liners cannot work, and there is no package that provides them.

## What each command does

Every command is identical except for the icon name at the end. It does four things in order:

- `killall yab` — quits Yab first, since icons are only read at launch
- `defaults write ... appearance.appIcon.unlocked.<name> -bool true` — unlocks this icon; skip it and any un-unlocked icon gets reset to default
- `defaults write ... appearance.appIcon -string <name>` — selects the icon
- `open -a Yab` — relaunches Yab with the new icon applied

## Short version

Every icon below also carries a minimal `defaults write` — the same shape as Arc's icon switch. It needs nothing but `defaults`:

```sh
defaults write dev.serafim.fast appearance.appIcon -string <name>
```

It only writes the preference, so:

- it does not quit or relaunch Yab — quit and reopen the app yourself, otherwise the icon stays as it was
- it does not unlock the icon — an icon that was never unlocked is reset to `original` on the next launch, so run the full command once for it first

## Icons

Each icon is followed by the full command, then the minimal one. Hover a code block to reveal the copy button.

<p align="center"><a id="prismatic-frost"></a><img src="docs/icons/01-prismatic-frost.png" width="120"><br><strong>Prismatic Frost</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.01-prismatic-frost -bool true; defaults write dev.serafim.fast appearance.appIcon -string 01-prismatic-frost; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 01-prismatic-frost
```

---

<p align="center"><a id="liquid-mercury"></a><img src="docs/icons/02-liquid-mercury.png" width="120"><br><strong>Liquid Mercury</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.02-liquid-mercury -bool true; defaults write dev.serafim.fast appearance.appIcon -string 02-liquid-mercury; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 02-liquid-mercury
```

---

<p align="center"><a id="prism-spectral"></a><img src="docs/icons/04-prism-spectral.png" width="120"><br><strong>Prism Spectral</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.04-prism-spectral -bool true; defaults write dev.serafim.fast appearance.appIcon -string 04-prism-spectral; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 04-prism-spectral
```

---

<p align="center"><a id="ember"></a><img src="docs/icons/06-ember.png" width="120"><br><strong>Ember</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.06-ember -bool true; defaults write dev.serafim.fast appearance.appIcon -string 06-ember; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 06-ember
```

---

<p align="center"><a id="flat"></a><img src="docs/icons/07-flat.png" width="120"><br><strong>Flat</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.07-flat -bool true; defaults write dev.serafim.fast appearance.appIcon -string 07-flat; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 07-flat
```

---

<p align="center"><a id="watercolor-glass"></a><img src="docs/icons/08-watercolor-glass.png" width="120"><br><strong>Watercolor Glass</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.08-watercolor-glass -bool true; defaults write dev.serafim.fast appearance.appIcon -string 08-watercolor-glass; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 08-watercolor-glass
```

---

<p align="center"><a id="wax-seal"></a><img src="docs/icons/11-wax-seal.png" width="120"><br><strong>Wax Seal</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.11-wax-seal -bool true; defaults write dev.serafim.fast appearance.appIcon -string 11-wax-seal; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 11-wax-seal
```

---

<p align="center"><a id="friendship-bracelet"></a><img src="docs/icons/12-friendship-bracelet.png" width="120"><br><strong>Friendship Bracelet</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.12-friendship-bracelet -bool true; defaults write dev.serafim.fast appearance.appIcon -string 12-friendship-bracelet; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 12-friendship-bracelet
```

---

<p align="center"><a id="golden-ticket"></a><img src="docs/icons/13-golden-ticket.png" width="120"><br><strong>Golden Ticket</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.13-golden-ticket -bool true; defaults write dev.serafim.fast appearance.appIcon -string 13-golden-ticket; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 13-golden-ticket
```

---

<p align="center"><a id="yearbook"></a><img src="docs/icons/14-yearbook.png" width="120"><br><strong>Yearbook</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.14-yearbook -bool true; defaults write dev.serafim.fast appearance.appIcon -string 14-yearbook; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 14-yearbook
```

---

<p align="center"><a id="arcade"></a><img src="docs/icons/15-arcade.png" width="120"><br><strong>Arcade</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.15-arcade -bool true; defaults write dev.serafim.fast appearance.appIcon -string 15-arcade; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 15-arcade
```

---

<p align="center"><a id="halloween-pumpkin"></a><img src="docs/icons/16-halloween-pumpkin.png" width="120"><br><strong>Pumpkin</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.16-halloween-pumpkin -bool true; defaults write dev.serafim.fast appearance.appIcon -string 16-halloween-pumpkin; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 16-halloween-pumpkin
```

---

<p align="center"><a id="halloween-ghost"></a><img src="docs/icons/17-halloween-ghost.png" width="120"><br><strong>Ghost</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.17-halloween-ghost -bool true; defaults write dev.serafim.fast appearance.appIcon -string 17-halloween-ghost; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 17-halloween-ghost
```

---

<p align="center"><a id="halloween-mummy"></a><img src="docs/icons/18-halloween-mummy.png" width="120"><br><strong>Mummy</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.18-halloween-mummy -bool true; defaults write dev.serafim.fast appearance.appIcon -string 18-halloween-mummy; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 18-halloween-mummy
```

---

<p align="center"><a id="halloween-witch"></a><img src="docs/icons/19-halloween-witch.png" width="120"><br><strong>Witch</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.19-halloween-witch -bool true; defaults write dev.serafim.fast appearance.appIcon -string 19-halloween-witch; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 19-halloween-witch
```

---

<p align="center"><a id="first-edition"></a><img src="docs/icons/20-first-edition.png" width="120"><br><strong>First Edition</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.20-first-edition -bool true; defaults write dev.serafim.fast appearance.appIcon -string 20-first-edition; open -a Yab
```

Minimal — writes the setting only, restart Yab yourself:

```sh
defaults write dev.serafim.fast appearance.appIcon -string 20-first-edition
```

`90-charm-ground` can't be changed this way — see **Notes** below.

## Notes

- `90-charm-ground` doesn't work: it reads `invite.charm.left`, `invite.charm.right`, and `invite.charm.apart`, which Yab resyncs on every launch. Without a real mutual best-friend pairing, it reverts to `original`.
- Only `~/Library/Preferences/dev.serafim.fast.plist` is touched — the app bundle itself isn't modified, so auto-updates aren't affected.

## Reset

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon -string original; open -a Yab
```

## Credits

Icons extracted from `/Applications/yab.app/Contents/Resources/AppIcons/*.icns`, tested on version 0.51.0.

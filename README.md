# Change Yab App Icon

A collection of commands that change the Yab app icon on macOS — including icons that aren't unlocked by default.

更换 Yab 图标的命令集合，连默认没解锁的图标也能用这种方式强制开启。

## What each command does
命令里包含什么

Every command is identical except for the icon name at the end. It does four things in order:

每条命令除了末尾的图标名不同，其余都一样，依次做四件事：

- `killall yab` — quits Yab first, since icons are only read at launch<br>
  先把 Yab 关掉，图标只在启动时读一次
- `defaults write ... appearance.appIcon.unlocked.<name> -bool true` — unlocks this icon; skip it and any un-unlocked icon gets reset to default<br>
  写这个图标的解锁位，不写的话没解锁的会被改回默认
- `defaults write ... appearance.appIcon -string <name>` — selects the icon<br>
  写选中的图标
- `open -a Yab` — relaunches Yab with the new icon applied<br>
  重新打开，图标就换了

## Icons
图标

Each icon is followed by its command. Hover the code block to reveal the copy button.

每个图标下面跟着一条命令，代码块右上角悬停会出现复制按钮。

<p align="center"><img src="docs/icons/01-prismatic-frost.png" width="120"><br><strong>Prismatic Frost</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.01-prismatic-frost -bool true; defaults write dev.serafim.fast appearance.appIcon -string 01-prismatic-frost; open -a Yab
```

---

<p align="center"><img src="docs/icons/02-liquid-mercury.png" width="120"><br><strong>Liquid Mercury</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.02-liquid-mercury -bool true; defaults write dev.serafim.fast appearance.appIcon -string 02-liquid-mercury; open -a Yab
```

---

<p align="center"><img src="docs/icons/04-prism-spectral.png" width="120"><br><strong>Prism Spectral</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.04-prism-spectral -bool true; defaults write dev.serafim.fast appearance.appIcon -string 04-prism-spectral; open -a Yab
```

---

<p align="center"><img src="docs/icons/06-ember.png" width="120"><br><strong>Ember</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.06-ember -bool true; defaults write dev.serafim.fast appearance.appIcon -string 06-ember; open -a Yab
```

---

<p align="center"><img src="docs/icons/07-flat.png" width="120"><br><strong>Flat</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.07-flat -bool true; defaults write dev.serafim.fast appearance.appIcon -string 07-flat; open -a Yab
```

---

<p align="center"><img src="docs/icons/08-watercolor-glass.png" width="120"><br><strong>Watercolor Glass</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.08-watercolor-glass -bool true; defaults write dev.serafim.fast appearance.appIcon -string 08-watercolor-glass; open -a Yab
```

---

<p align="center"><img src="docs/icons/11-wax-seal.png" width="120"><br><strong>Wax Seal</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.11-wax-seal -bool true; defaults write dev.serafim.fast appearance.appIcon -string 11-wax-seal; open -a Yab
```

---

<p align="center"><img src="docs/icons/12-friendship-bracelet.png" width="120"><br><strong>Friendship Bracelet</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.12-friendship-bracelet -bool true; defaults write dev.serafim.fast appearance.appIcon -string 12-friendship-bracelet; open -a Yab
```

---

<p align="center"><img src="docs/icons/13-golden-ticket.png" width="120"><br><strong>Golden Ticket</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.13-golden-ticket -bool true; defaults write dev.serafim.fast appearance.appIcon -string 13-golden-ticket; open -a Yab
```

---

<p align="center"><img src="docs/icons/14-yearbook.png" width="120"><br><strong>Yearbook</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.14-yearbook -bool true; defaults write dev.serafim.fast appearance.appIcon -string 14-yearbook; open -a Yab
```

---

<p align="center"><img src="docs/icons/15-arcade.png" width="120"><br><strong>Arcade</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.15-arcade -bool true; defaults write dev.serafim.fast appearance.appIcon -string 15-arcade; open -a Yab
```

---

<p align="center"><img src="docs/icons/16-halloween-pumpkin.png" width="120"><br><strong>Pumpkin</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.16-halloween-pumpkin -bool true; defaults write dev.serafim.fast appearance.appIcon -string 16-halloween-pumpkin; open -a Yab
```

---

<p align="center"><img src="docs/icons/17-halloween-ghost.png" width="120"><br><strong>Ghost</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.17-halloween-ghost -bool true; defaults write dev.serafim.fast appearance.appIcon -string 17-halloween-ghost; open -a Yab
```

---

<p align="center"><img src="docs/icons/18-halloween-mummy.png" width="120"><br><strong>Mummy</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.18-halloween-mummy -bool true; defaults write dev.serafim.fast appearance.appIcon -string 18-halloween-mummy; open -a Yab
```

---

<p align="center"><img src="docs/icons/19-halloween-witch.png" width="120"><br><strong>Witch</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.19-halloween-witch -bool true; defaults write dev.serafim.fast appearance.appIcon -string 19-halloween-witch; open -a Yab
```

---

<p align="center"><img src="docs/icons/20-first-edition.png" width="120"><br><strong>First Edition</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.20-first-edition -bool true; defaults write dev.serafim.fast appearance.appIcon -string 20-first-edition; open -a Yab
```

`90-charm-ground` can't be changed this way — see **Notes** below.

`90-charm-ground` 换不了，见下方「说明」。

## Notes
说明

- `90-charm-ground` doesn't work: it reads `invite.charm.left`, `invite.charm.right`, and `invite.charm.apart`, which Yab resyncs on every launch. Without a real mutual best-friend pairing, it reverts to `original`.<br>
  `90-charm-ground` 用不了。它查的是 `invite.charm.left`、`invite.charm.right`、`invite.charm.apart`，这几个值每次启动都会被同步覆盖，没有真的互设 best friend 就会回到 `original`。
- Only `~/Library/Preferences/dev.serafim.fast.plist` is touched — the app bundle itself isn't modified, so auto-updates aren't affected.<br>
  改的只有 `~/Library/Preferences/dev.serafim.fast.plist`，不碰 app 包，不影响自动更新。

## Reset
还原

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon -string original; open -a Yab
```

## Credits
备注

Icons extracted from `/Applications/yab.app/Contents/Resources/AppIcons/*.icns`, tested on version 0.51.0.

图片从 `/Applications/yab.app/Contents/Resources/AppIcons/*.icns` 导出，测试版本 0.51.0。

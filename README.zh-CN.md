# Yab 换图标

[English](README.md) | **中文**

更换 Yab 浏览器图标的命令集合，连默认没解锁的图标也能用这种方式强制开启。

## 图标总览

点图标直接跳到对应的命令。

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

`90-charm-ground` 没放进来 —— 这个改不了，见 [说明](#说明)。

## 前置依赖

每条一行命令都由四个 shell 命令用 `;` 串起来。macOS 自带这四个，不用装：

| 命令 | macOS 上的路径 |
|------|-----------------|
| `killall` | `/usr/bin/killall` |
| `sleep` | `/bin/sleep` |
| `defaults` | `/usr/bin/defaults` |
| `open` | `/usr/bin/open` |

检查一下：

```sh
command -v killall sleep defaults open
```

这四步是用 `;` 连的，缺了哪个都不会中断后面的步骤，结果是「跑完了但没换成」：

- 没有 `killall` —— Yab 根本没退出，`open -a Yab` 只是把窗口切到前面，图标还是原来的
- 没有 `defaults` —— 偏好没写进去，图标还是原来的
- 没有 `open` —— Yab 停在那儿不启动，得自己手动打开

`defaults` 和 `open` 是 macOS 专有的，Linux 和纯 Windows shell 里没有，也没有能装来替代的包。

## 命令里包含什么

每条命令除了末尾的图标名不同，其余都一样，依次做四件事：

- `killall yab` — 先把 Yab 关掉，图标只在启动时读一次
- `defaults write ... appearance.appIcon.unlocked.<名字> -bool true` — 写这个图标的解锁位，不写的话没解锁的会被改回默认
- `defaults write ... appearance.appIcon -string <名字>` — 写选中的图标
- `open -a Yab` — 重新打开，图标就换了

## 简版命令

每个图标下面还附一条最小版 `defaults write`，和 Arc 换图标的写法一样，只依赖 `defaults`：

```sh
defaults write dev.serafim.fast appearance.appIcon -string <名字>
```

它只写偏好，所以：

- 不关也不开 Yab —— 自己退出再重新打开，否则图标不会变
- 不解锁图标 —— 从没解锁过的图标会在下次启动时被改回 `original`，第一次要先用完整版跑一遍

## 图标

每个图标下面先是完整命令，再是简版命令；代码块右上角悬停会出现复制按钮。

<p align="center"><a id="prismatic-frost"></a><img src="docs/icons/01-prismatic-frost.png" width="120"><br><strong>Prismatic Frost</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.01-prismatic-frost -bool true; defaults write dev.serafim.fast appearance.appIcon -string 01-prismatic-frost; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 01-prismatic-frost
```

---

<p align="center"><a id="liquid-mercury"></a><img src="docs/icons/02-liquid-mercury.png" width="120"><br><strong>Liquid Mercury</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.02-liquid-mercury -bool true; defaults write dev.serafim.fast appearance.appIcon -string 02-liquid-mercury; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 02-liquid-mercury
```

---

<p align="center"><a id="prism-spectral"></a><img src="docs/icons/04-prism-spectral.png" width="120"><br><strong>Prism Spectral</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.04-prism-spectral -bool true; defaults write dev.serafim.fast appearance.appIcon -string 04-prism-spectral; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 04-prism-spectral
```

---

<p align="center"><a id="ember"></a><img src="docs/icons/06-ember.png" width="120"><br><strong>Ember</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.06-ember -bool true; defaults write dev.serafim.fast appearance.appIcon -string 06-ember; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 06-ember
```

---

<p align="center"><a id="flat"></a><img src="docs/icons/07-flat.png" width="120"><br><strong>Flat</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.07-flat -bool true; defaults write dev.serafim.fast appearance.appIcon -string 07-flat; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 07-flat
```

---

<p align="center"><a id="watercolor-glass"></a><img src="docs/icons/08-watercolor-glass.png" width="120"><br><strong>Watercolor Glass</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.08-watercolor-glass -bool true; defaults write dev.serafim.fast appearance.appIcon -string 08-watercolor-glass; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 08-watercolor-glass
```

---

<p align="center"><a id="wax-seal"></a><img src="docs/icons/11-wax-seal.png" width="120"><br><strong>Wax Seal</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.11-wax-seal -bool true; defaults write dev.serafim.fast appearance.appIcon -string 11-wax-seal; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 11-wax-seal
```

---

<p align="center"><a id="friendship-bracelet"></a><img src="docs/icons/12-friendship-bracelet.png" width="120"><br><strong>Friendship Bracelet</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.12-friendship-bracelet -bool true; defaults write dev.serafim.fast appearance.appIcon -string 12-friendship-bracelet; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 12-friendship-bracelet
```

---

<p align="center"><a id="golden-ticket"></a><img src="docs/icons/13-golden-ticket.png" width="120"><br><strong>Golden Ticket</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.13-golden-ticket -bool true; defaults write dev.serafim.fast appearance.appIcon -string 13-golden-ticket; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 13-golden-ticket
```

---

<p align="center"><a id="yearbook"></a><img src="docs/icons/14-yearbook.png" width="120"><br><strong>Yearbook</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.14-yearbook -bool true; defaults write dev.serafim.fast appearance.appIcon -string 14-yearbook; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 14-yearbook
```

---

<p align="center"><a id="arcade"></a><img src="docs/icons/15-arcade.png" width="120"><br><strong>Arcade</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.15-arcade -bool true; defaults write dev.serafim.fast appearance.appIcon -string 15-arcade; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 15-arcade
```

---

<p align="center"><a id="halloween-pumpkin"></a><img src="docs/icons/16-halloween-pumpkin.png" width="120"><br><strong>Pumpkin</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.16-halloween-pumpkin -bool true; defaults write dev.serafim.fast appearance.appIcon -string 16-halloween-pumpkin; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 16-halloween-pumpkin
```

---

<p align="center"><a id="halloween-ghost"></a><img src="docs/icons/17-halloween-ghost.png" width="120"><br><strong>Ghost</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.17-halloween-ghost -bool true; defaults write dev.serafim.fast appearance.appIcon -string 17-halloween-ghost; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 17-halloween-ghost
```

---

<p align="center"><a id="halloween-mummy"></a><img src="docs/icons/18-halloween-mummy.png" width="120"><br><strong>Mummy</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.18-halloween-mummy -bool true; defaults write dev.serafim.fast appearance.appIcon -string 18-halloween-mummy; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 18-halloween-mummy
```

---

<p align="center"><a id="halloween-witch"></a><img src="docs/icons/19-halloween-witch.png" width="120"><br><strong>Witch</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.19-halloween-witch -bool true; defaults write dev.serafim.fast appearance.appIcon -string 19-halloween-witch; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 19-halloween-witch
```

---

<p align="center"><a id="first-edition"></a><img src="docs/icons/20-first-edition.png" width="120"><br><strong>First Edition</strong></p>

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.20-first-edition -bool true; defaults write dev.serafim.fast appearance.appIcon -string 20-first-edition; open -a Yab
```

简版 —— 只写偏好，自己重开 Yab：

```sh
defaults write dev.serafim.fast appearance.appIcon -string 20-first-edition
```

`90-charm-ground` 换不了，见下方「说明」。

## 说明

- `90-charm-ground` 用不了。它查的是 `invite.charm.left`、`invite.charm.right`、`invite.charm.apart`，这几个值每次启动都会被同步覆盖，没有真的互设 best friend 就会回到 `original`。
- 改的只有 `~/Library/Preferences/dev.serafim.fast.plist`，不碰 app 包，不影响自动更新。

## 还原

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon -string original; open -a Yab
```

## 备注

图片从 `/Applications/yab.app/Contents/Resources/AppIcons/*.icns` 导出，测试版本 0.51.0。

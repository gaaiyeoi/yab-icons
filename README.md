# Yab 换图标

Yab 的图标除了四个默认的，其余都要拉朋友或发帖才给用。名字就存在偏好里，写进去重启即可。

## 先解锁

跑一次，以后换图标不用再管：

```sh
for i in 01-prismatic-frost 02-liquid-mercury 04-prism-spectral 06-ember 07-flat 08-watercolor-glass 11-wax-seal 12-friendship-bracelet 13-golden-ticket 14-yearbook 15-arcade 16-halloween-pumpkin 17-halloween-ghost 18-halloween-mummy 19-halloween-witch 20-first-edition; do defaults write dev.serafim.fast appearance.appIcon.unlocked.$i -bool true; done
```

## 图标

**<img src="docs/icons/01-prismatic-frost.png" width="28"> Prismatic Frost**

```sh
defaults write dev.serafim.fast appearance.appIcon 01-prismatic-frost
```

**<img src="docs/icons/02-liquid-mercury.png" width="28"> Liquid Mercury**

```sh
defaults write dev.serafim.fast appearance.appIcon 02-liquid-mercury
```

**<img src="docs/icons/04-prism-spectral.png" width="28"> Prism Spectral**

```sh
defaults write dev.serafim.fast appearance.appIcon 04-prism-spectral
```

**<img src="docs/icons/06-ember.png" width="28"> Ember**

```sh
defaults write dev.serafim.fast appearance.appIcon 06-ember
```

**<img src="docs/icons/07-flat.png" width="28"> Flat**

```sh
defaults write dev.serafim.fast appearance.appIcon 07-flat
```

**<img src="docs/icons/08-watercolor-glass.png" width="28"> Watercolor Glass**

```sh
defaults write dev.serafim.fast appearance.appIcon 08-watercolor-glass
```

**<img src="docs/icons/11-wax-seal.png" width="28"> Wax Seal**

```sh
defaults write dev.serafim.fast appearance.appIcon 11-wax-seal
```

**<img src="docs/icons/12-friendship-bracelet.png" width="28"> Friendship Bracelet**

```sh
defaults write dev.serafim.fast appearance.appIcon 12-friendship-bracelet
```

**<img src="docs/icons/13-golden-ticket.png" width="28"> Golden Ticket**

```sh
defaults write dev.serafim.fast appearance.appIcon 13-golden-ticket
```

**<img src="docs/icons/14-yearbook.png" width="28"> Yearbook**

```sh
defaults write dev.serafim.fast appearance.appIcon 14-yearbook
```

**<img src="docs/icons/15-arcade.png" width="28"> Arcade**

```sh
defaults write dev.serafim.fast appearance.appIcon 15-arcade
```

**<img src="docs/icons/16-halloween-pumpkin.png" width="28"> Pumpkin**

```sh
defaults write dev.serafim.fast appearance.appIcon 16-halloween-pumpkin
```

**<img src="docs/icons/17-halloween-ghost.png" width="28"> Ghost**

```sh
defaults write dev.serafim.fast appearance.appIcon 17-halloween-ghost
```

**<img src="docs/icons/18-halloween-mummy.png" width="28"> Mummy**

```sh
defaults write dev.serafim.fast appearance.appIcon 18-halloween-mummy
```

**<img src="docs/icons/19-halloween-witch.png" width="28"> Witch**

```sh
defaults write dev.serafim.fast appearance.appIcon 19-halloween-witch
```

**<img src="docs/icons/20-first-edition.png" width="28"> First Edition**

```sh
defaults write dev.serafim.fast appearance.appIcon 20-first-edition
```

`90-charm-ground` 换不了，见下面。

## 步骤

1. 先退出 Yab：`⌘Q`，关窗口不算
2. 粘一条命令，回车
3. `open -a Yab`

## 说明

- 图标只在启动时读一次，所以要先退再写再开，运行中改值不会变。
- `90-charm-ground` 用不了。它查的是 `invite.charm.left`、`invite.charm.right`、`invite.charm.apart`，这几个值每次启动都会被同步覆盖，没有真的互设 best friend 就会回到 `original`。
- 改的只有 `~/Library/Preferences/dev.serafim.fast.plist`，不碰 app 包，不影响自动更新。

## 还原

```sh
defaults write dev.serafim.fast appearance.appIcon original
```

## 备注

图片从 `/Applications/yab.app/Contents/Resources/AppIcons/*.icns` 导出，测试版本 0.51.0。

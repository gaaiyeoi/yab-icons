# Yab 换图标

Yab 的图标除了四个默认的，其余都要拉朋友或发帖才给用。名字就存在偏好里，写进去重启即可。

## 先解锁

下面这条跑一次就行，把 16 个图标的解锁位都写上，之后换图标不用再管：

```sh
for i in 01-prismatic-frost 02-liquid-mercury 04-prism-spectral 06-ember 07-flat 08-watercolor-glass 11-wax-seal 12-friendship-bracelet 13-golden-ticket 14-yearbook 15-arcade 16-halloween-pumpkin 17-halloween-ghost 18-halloween-mummy 19-halloween-witch 20-first-edition; do defaults write dev.serafim.fast appearance.appIcon.unlocked.$i -bool true; done
```

## 命令

| 图标 | 命令 |
|---|---|
| <img src="docs/icons/01-prismatic-frost.png" width="40"> Prismatic Frost | `defaults write dev.serafim.fast appearance.appIcon -string 01-prismatic-frost` |
| <img src="docs/icons/02-liquid-mercury.png" width="40"> Liquid Mercury | `defaults write dev.serafim.fast appearance.appIcon -string 02-liquid-mercury` |
| <img src="docs/icons/04-prism-spectral.png" width="40"> Prism Spectral | `defaults write dev.serafim.fast appearance.appIcon -string 04-prism-spectral` |
| <img src="docs/icons/06-ember.png" width="40"> Ember | `defaults write dev.serafim.fast appearance.appIcon -string 06-ember` |
| <img src="docs/icons/07-flat.png" width="40"> Flat | `defaults write dev.serafim.fast appearance.appIcon -string 07-flat` |
| <img src="docs/icons/08-watercolor-glass.png" width="40"> Watercolor Glass | `defaults write dev.serafim.fast appearance.appIcon -string 08-watercolor-glass` |
| <img src="docs/icons/11-wax-seal.png" width="40"> Wax Seal | `defaults write dev.serafim.fast appearance.appIcon -string 11-wax-seal` |
| <img src="docs/icons/12-friendship-bracelet.png" width="40"> Friendship Bracelet | `defaults write dev.serafim.fast appearance.appIcon -string 12-friendship-bracelet` |
| <img src="docs/icons/13-golden-ticket.png" width="40"> Golden Ticket | `defaults write dev.serafim.fast appearance.appIcon -string 13-golden-ticket` |
| <img src="docs/icons/14-yearbook.png" width="40"> Yearbook | `defaults write dev.serafim.fast appearance.appIcon -string 14-yearbook` |
| <img src="docs/icons/15-arcade.png" width="40"> Arcade | `defaults write dev.serafim.fast appearance.appIcon -string 15-arcade` |
| <img src="docs/icons/16-halloween-pumpkin.png" width="40"> Pumpkin | `defaults write dev.serafim.fast appearance.appIcon -string 16-halloween-pumpkin` |
| <img src="docs/icons/17-halloween-ghost.png" width="40"> Ghost | `defaults write dev.serafim.fast appearance.appIcon -string 17-halloween-ghost` |
| <img src="docs/icons/18-halloween-mummy.png" width="40"> Mummy | `defaults write dev.serafim.fast appearance.appIcon -string 18-halloween-mummy` |
| <img src="docs/icons/19-halloween-witch.png" width="40"> Witch | `defaults write dev.serafim.fast appearance.appIcon -string 19-halloween-witch` |
| <img src="docs/icons/20-first-edition.png" width="40"> First Edition | `defaults write dev.serafim.fast appearance.appIcon -string 20-first-edition` |
| <img src="docs/icons/90-charm-ground.png" width="40"> Charm | 换不了，见下面 |

## 步骤

1. 先退出 Yab：`⌘Q`，关窗口不算
2. 粘一条命令，回车
3. `open -a Yab`

图标只在启动时读一次，所以顺序是先退再写再开。

## 说明

- 上面那段 `unlocked` 是解锁位，写了就不会被打回。没写的话，朋友数不够的图标启动时会被改回默认。
- `90-charm-ground` 用不了。它查的是 `invite.charm.left`、`invite.charm.right`、`invite.charm.apart`，这几个值每次启动都会被同步覆盖，没有真的互设 best friend 就会回到 `original`。
- 改的只有 `~/Library/Preferences/dev.serafim.fast.plist`，不碰 app 包，不影响自动更新。

## 还原

```sh
defaults write dev.serafim.fast appearance.appIcon -string original
```

## 备注

图片从 `/Applications/yab.app/Contents/Resources/AppIcons/*.icns` 导出，测试版本 0.51.0。

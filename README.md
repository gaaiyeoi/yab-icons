# Yab 换图标

Yab 的图标除了四个默认的，其余都要拉朋友或发帖才给用。名字就存在偏好里，写进去重启即可。

## 命令里包含什么

每条命令都一样，只是末尾的图标名不同，依次做四件事：

- `killall yab` 先把 Yab 关掉，图标只在启动时读一次
- `defaults write ... appearance.appIcon.unlocked.<名字> -bool true` 写这个图标的解锁位，不写的话没解锁的会被改回默认
- `defaults write ... appearance.appIcon -string <名字>` 写选中的图标
- `open -a Yab` 重新打开，图标就换了

## 图标

| 图标 | 命令 |
|---|---|
| <img src="docs/icons/01-prismatic-frost.png" width="160"><br>**Prismatic&nbsp;Frost** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.01-prismatic-frost -bool true; defaults write dev.serafim.fast appearance.appIcon -string 01-prismatic-frost; open -a Yab` |
| <img src="docs/icons/02-liquid-mercury.png" width="160"><br>**Liquid&nbsp;Mercury** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.02-liquid-mercury -bool true; defaults write dev.serafim.fast appearance.appIcon -string 02-liquid-mercury; open -a Yab` |
| <img src="docs/icons/04-prism-spectral.png" width="160"><br>**Prism&nbsp;Spectral** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.04-prism-spectral -bool true; defaults write dev.serafim.fast appearance.appIcon -string 04-prism-spectral; open -a Yab` |
| <img src="docs/icons/06-ember.png" width="160"><br>**Ember** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.06-ember -bool true; defaults write dev.serafim.fast appearance.appIcon -string 06-ember; open -a Yab` |
| <img src="docs/icons/07-flat.png" width="160"><br>**Flat** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.07-flat -bool true; defaults write dev.serafim.fast appearance.appIcon -string 07-flat; open -a Yab` |
| <img src="docs/icons/08-watercolor-glass.png" width="160"><br>**Watercolor&nbsp;Glass** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.08-watercolor-glass -bool true; defaults write dev.serafim.fast appearance.appIcon -string 08-watercolor-glass; open -a Yab` |
| <img src="docs/icons/11-wax-seal.png" width="160"><br>**Wax&nbsp;Seal** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.11-wax-seal -bool true; defaults write dev.serafim.fast appearance.appIcon -string 11-wax-seal; open -a Yab` |
| <img src="docs/icons/12-friendship-bracelet.png" width="160"><br>**Friendship&nbsp;Bracelet** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.12-friendship-bracelet -bool true; defaults write dev.serafim.fast appearance.appIcon -string 12-friendship-bracelet; open -a Yab` |
| <img src="docs/icons/13-golden-ticket.png" width="160"><br>**Golden&nbsp;Ticket** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.13-golden-ticket -bool true; defaults write dev.serafim.fast appearance.appIcon -string 13-golden-ticket; open -a Yab` |
| <img src="docs/icons/14-yearbook.png" width="160"><br>**Yearbook** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.14-yearbook -bool true; defaults write dev.serafim.fast appearance.appIcon -string 14-yearbook; open -a Yab` |
| <img src="docs/icons/15-arcade.png" width="160"><br>**Arcade** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.15-arcade -bool true; defaults write dev.serafim.fast appearance.appIcon -string 15-arcade; open -a Yab` |
| <img src="docs/icons/16-halloween-pumpkin.png" width="160"><br>**Pumpkin** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.16-halloween-pumpkin -bool true; defaults write dev.serafim.fast appearance.appIcon -string 16-halloween-pumpkin; open -a Yab` |
| <img src="docs/icons/17-halloween-ghost.png" width="160"><br>**Ghost** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.17-halloween-ghost -bool true; defaults write dev.serafim.fast appearance.appIcon -string 17-halloween-ghost; open -a Yab` |
| <img src="docs/icons/18-halloween-mummy.png" width="160"><br>**Mummy** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.18-halloween-mummy -bool true; defaults write dev.serafim.fast appearance.appIcon -string 18-halloween-mummy; open -a Yab` |
| <img src="docs/icons/19-halloween-witch.png" width="160"><br>**Witch** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.19-halloween-witch -bool true; defaults write dev.serafim.fast appearance.appIcon -string 19-halloween-witch; open -a Yab` |
| <img src="docs/icons/20-first-edition.png" width="160"><br>**First&nbsp;Edition** | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.20-first-edition -bool true; defaults write dev.serafim.fast appearance.appIcon -string 20-first-edition; open -a Yab` |

`90-charm-ground` 换不了，见下面。

## 说明

- `90-charm-ground` 用不了。它查的是 `invite.charm.left`、`invite.charm.right`、`invite.charm.apart`，这几个值每次启动都会被同步覆盖，没有真的互设 best friend 就会回到 `original`。
- 改的只有 `~/Library/Preferences/dev.serafim.fast.plist`，不碰 app 包，不影响自动更新。

## 还原

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon -string original; open -a Yab
```

## 备注

图片从 `/Applications/yab.app/Contents/Resources/AppIcons/*.icns` 导出，测试版本 0.51.0。

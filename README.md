# Yab 换图标

Yab 的外观设置里，除了四个默认图标，其余都要拉朋友或发帖才给用。下面一行命令换一个图标，粘进终端回车就行，Yab 会自己退出再启动。

## 命令

| 图标 | 命令 |
|---|---|
| <img src="docs/icons/01-prismatic-frost.png" width="40"> Prismatic Frost | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.01-prismatic-frost -bool true; defaults write dev.serafim.fast appearance.appIcon -string 01-prismatic-frost; open -a Yab` |
| <img src="docs/icons/02-liquid-mercury.png" width="40"> Liquid Mercury | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.02-liquid-mercury -bool true; defaults write dev.serafim.fast appearance.appIcon -string 02-liquid-mercury; open -a Yab` |
| <img src="docs/icons/04-prism-spectral.png" width="40"> Prism Spectral | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.04-prism-spectral -bool true; defaults write dev.serafim.fast appearance.appIcon -string 04-prism-spectral; open -a Yab` |
| <img src="docs/icons/06-ember.png" width="40"> Ember | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.06-ember -bool true; defaults write dev.serafim.fast appearance.appIcon -string 06-ember; open -a Yab` |
| <img src="docs/icons/07-flat.png" width="40"> Flat | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.07-flat -bool true; defaults write dev.serafim.fast appearance.appIcon -string 07-flat; open -a Yab` |
| <img src="docs/icons/08-watercolor-glass.png" width="40"> Watercolor Glass | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.08-watercolor-glass -bool true; defaults write dev.serafim.fast appearance.appIcon -string 08-watercolor-glass; open -a Yab` |
| <img src="docs/icons/11-wax-seal.png" width="40"> Wax Seal | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.11-wax-seal -bool true; defaults write dev.serafim.fast appearance.appIcon -string 11-wax-seal; open -a Yab` |
| <img src="docs/icons/12-friendship-bracelet.png" width="40"> Friendship Bracelet | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.12-friendship-bracelet -bool true; defaults write dev.serafim.fast appearance.appIcon -string 12-friendship-bracelet; open -a Yab` |
| <img src="docs/icons/13-golden-ticket.png" width="40"> Golden Ticket | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.13-golden-ticket -bool true; defaults write dev.serafim.fast appearance.appIcon -string 13-golden-ticket; open -a Yab` |
| <img src="docs/icons/14-yearbook.png" width="40"> Yearbook | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.14-yearbook -bool true; defaults write dev.serafim.fast appearance.appIcon -string 14-yearbook; open -a Yab` |
| <img src="docs/icons/15-arcade.png" width="40"> Arcade | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.15-arcade -bool true; defaults write dev.serafim.fast appearance.appIcon -string 15-arcade; open -a Yab` |
| <img src="docs/icons/16-halloween-pumpkin.png" width="40"> Pumpkin | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.16-halloween-pumpkin -bool true; defaults write dev.serafim.fast appearance.appIcon -string 16-halloween-pumpkin; open -a Yab` |
| <img src="docs/icons/17-halloween-ghost.png" width="40"> Ghost | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.17-halloween-ghost -bool true; defaults write dev.serafim.fast appearance.appIcon -string 17-halloween-ghost; open -a Yab` |
| <img src="docs/icons/18-halloween-mummy.png" width="40"> Mummy | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.18-halloween-mummy -bool true; defaults write dev.serafim.fast appearance.appIcon -string 18-halloween-mummy; open -a Yab` |
| <img src="docs/icons/19-halloween-witch.png" width="40"> Witch | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.19-halloween-witch -bool true; defaults write dev.serafim.fast appearance.appIcon -string 19-halloween-witch; open -a Yab` |
| <img src="docs/icons/20-first-edition.png" width="40"> First Edition | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.20-first-edition -bool true; defaults write dev.serafim.fast appearance.appIcon -string 20-first-edition; open -a Yab` |
| <img src="docs/icons/90-charm-ground.png" width="40"> Charm | `killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon.unlocked.90-charm-ground -bool true; defaults write dev.serafim.fast appearance.appIcon -string 90-charm-ground; open -a Yab` |

## 步骤

1. 复制上面任意一行的命令
2. 打开 `终端`，粘贴回车
3. Yab 自己重启，Dock 图标就换了

## 说明

命令里的 `appearance.appIcon.unlocked.<名字>` 是解锁开关。启动时先读它，为真就直接放行，朋友数、发帖收据、万圣节日期窗口都在它之后才判，所以前面 16 个一视同仁，都是一条命令。

`90-charm-ground` 是例外：它不看这个开关，看的是 `invite.charm.left` / `invite.charm.right` / `invite.charm.apart`。每次启动 app 会把 charm 状态同步回来（我这是 `apart=1`、`right` 被删掉），校验不过就打回 `original`。真要用它得和另一个人真的互设 best friend。

图标只在启动时校验一次，运行中改值界面不会变，所以命令先把 Yab 杀掉再写再启动。

改的只有 `~/Library/Preferences/dev.serafim.fast.plist`，不碰 app 包，不影响自动更新。

## 还原

```sh
killall yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon -string original; open -a Yab
```

## 备注

图片从 `/Applications/yab.app/Contents/Resources/AppIcons/*.icns` 导出，测试版本 0.51.0。

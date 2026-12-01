# Yab 换图标

Yab 的外观设置里，除了四个默认图标，其余都要拉朋友或发帖才给用。下面一行命令换一个图标，粘进终端回车就行，Yab 会自己退出再启动。

## 命令

| 图标 | 命令 |
|---|---|
| <img src="docs/icons/01-prismatic-frost.png" width="40"> Prismatic Frost | `killall Yab; sleep 1; defaults write dev.serafim.fast invite.joined -int 20; defaults write dev.serafim.fast appearance.appIcon -string 01-prismatic-frost; open -a Yab` |
| <img src="docs/icons/02-liquid-mercury.png" width="40"> Liquid Mercury | `killall Yab; sleep 1; defaults write dev.serafim.fast invite.joined -int 20; defaults write dev.serafim.fast appearance.appIcon -string 02-liquid-mercury; open -a Yab` |
| <img src="docs/icons/07-flat.png" width="40"> Flat | `killall Yab; sleep 1; defaults write dev.serafim.fast invite.joined -int 20; defaults write dev.serafim.fast appearance.appIcon -string 07-flat; open -a Yab` |
| <img src="docs/icons/08-watercolor-glass.png" width="40"> Watercolor Glass | `killall Yab; sleep 1; defaults write dev.serafim.fast invite.joined -int 20; defaults write dev.serafim.fast appearance.appIcon -string 08-watercolor-glass; open -a Yab` |
| <img src="docs/icons/11-wax-seal.png" width="40"> Wax Seal | `killall Yab; sleep 1; defaults write dev.serafim.fast invite.joined -int 20; defaults write dev.serafim.fast appearance.appIcon -string 11-wax-seal; open -a Yab` |
| <img src="docs/icons/12-friendship-bracelet.png" width="40"> Friendship Bracelet | `killall Yab; sleep 1; defaults write dev.serafim.fast invite.joined -int 20; defaults write dev.serafim.fast appearance.appIcon -string 12-friendship-bracelet; open -a Yab` |
| <img src="docs/icons/13-golden-ticket.png" width="40"> Golden Ticket | `killall Yab; sleep 1; defaults write dev.serafim.fast invite.joined -int 20; defaults write dev.serafim.fast appearance.appIcon -string 13-golden-ticket; open -a Yab` |
| <img src="docs/icons/14-yearbook.png" width="40"> Yearbook | `killall Yab; sleep 1; defaults write dev.serafim.fast invite.joined -int 20; defaults write dev.serafim.fast appearance.appIcon -string 14-yearbook; open -a Yab` |

## 步骤

1. 复制上面任意一行的命令
2. 打开 `终端`，粘贴回车
3. Yab 自己重启，Dock 图标就换了

## 说明

命令里那段 `invite.joined -int 20` 是好友数。图标只在启动时校验一次，拿它跟门槛比（Wax Seal 1、Friendship Bracelet 3、Golden Ticket 7、Yearbook 10），不够就把值打回 `original`。启动后这个数会被同步回真实值（我这是 0），所以每次冷启动都要重跑一遍命令，直接双击图标开会被打回默认。

改的只有 `~/Library/Preferences/dev.serafim.fast.plist`，不碰 app 包，不影响自动更新。

## 换不掉的

| 图标 | 原因 |
|---|---|
| <img src="docs/icons/04-prism-spectral.png" width="40"> `04-prism-spectral` Prism Spectral | 发帖奖励，服务端核对 X 链接 |
| <img src="docs/icons/06-ember.png" width="40"> `06-ember` Ember | 同上 |
| <img src="docs/icons/15-arcade.png" width="40"> `15-arcade` Arcade | 同上 |
| <img src="docs/icons/16-halloween-pumpkin.png" width="40"> `16-halloween-pumpkin` Pumpkin | 万圣节限定，按日期窗口判定 |
| <img src="docs/icons/17-halloween-ghost.png" width="40"> `17-halloween-ghost` Ghost | 同上 |
| <img src="docs/icons/18-halloween-mummy.png" width="40"> `18-halloween-mummy` Mummy | 同上 |
| <img src="docs/icons/19-halloween-witch.png" width="40"> `19-halloween-witch` Witch | 同上 |
| <img src="docs/icons/20-first-edition.png" width="40"> `20-first-edition` First Edition | 早期用户专属，入口已过 |
| <img src="docs/icons/90-charm-ground.png" width="40"> `90-charm-ground` Charm | 要和另一人互设 best friend |

发帖那三枚的依据是二进制里的 `One of three, for a post on X.` 和 `api/invites/post`，枚举下标没在汇编里对死。万圣节四条走 `halloweenAvailable(at:)` 的日期窗口。

## 还原

```sh
killall Yab; sleep 1; defaults write dev.serafim.fast appearance.appIcon -string original; open -a Yab
```

## 备注

图片从 `/Applications/yab.app/Contents/Resources/AppIcons/*.icns` 导出，测试版本 0.51.0。

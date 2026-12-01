# Yab 换图标

Yab 的图标要拉朋友或发帖才给用，但名字就存在偏好里。把下面这条命令里的 `ICON` 换成表里任意一个，粘进终端回车即可，Yab 会自己退出再启动。

```sh
ICON=12-friendship-bracelet; osascript -e 'quit app "Yab"'; sleep 1; defaults write dev.serafim.fast invite.joined -int 20; defaults write dev.serafim.fast "appearance.appIcon.unlocked.$ICON" -bool true; defaults write dev.serafim.fast appearance.appIcon -string $ICON; open -a Yab
```

17 个全都能换，包括下面那张「本来换不掉的」。

## 能换的

|     | 图标                 | 门槛 |
| --- | -------------------- | ---- |
| <img src="docs/icons/01-prismatic-frost.png" width="48">     | `01-prismatic-frost`  Prismatic Frost | 无 |
| <img src="docs/icons/02-liquid-mercury.png" width="48">      | `02-liquid-mercury`  Liquid Mercury   | 无 |
| <img src="docs/icons/07-flat.png" width="48">                | `07-flat`  Flat                       | 无 |
| <img src="docs/icons/08-watercolor-glass.png" width="48">    | `08-watercolor-glass`  Watercolor Glass | 无 |
| <img src="docs/icons/11-wax-seal.png" width="48">            | `11-wax-seal`  Wax Seal               | `invite.joined` ≥ 1 |
| <img src="docs/icons/12-friendship-bracelet.png" width="48"> | `12-friendship-bracelet`  Friendship Bracelet | ≥ 3 |
| <img src="docs/icons/13-golden-ticket.png" width="48">       | `13-golden-ticket`  Golden Ticket     | ≥ 7 |
| <img src="docs/icons/14-yearbook.png" width="48">            | `14-yearbook`  Yearbook               | ≥ 10 |

## 本来换不掉的

|     | 图标                  | 原因 |
| --- | --------------------- | ---- |
| <img src="docs/icons/04-prism-spectral.png" width="48">    | `04-prism-spectral`  Prism Spectral | 发帖奖励，服务端核对 X 链接 |
| <img src="docs/icons/06-ember.png" width="48">             | `06-ember`  Ember                   | 同上 |
| <img src="docs/icons/15-arcade.png" width="48">            | `15-arcade`  Arcade                 | 同上 |
| <img src="docs/icons/16-halloween-pumpkin.png" width="48"> | `16-halloween-pumpkin`  Pumpkin     | 万圣节限定，按日期窗口判定，12 月已过 |
| <img src="docs/icons/17-halloween-ghost.png" width="48">   | `17-halloween-ghost`  Ghost         | 同上 |
| <img src="docs/icons/18-halloween-mummy.png" width="48">   | `18-halloween-mummy`  Mummy         | 同上 |
| <img src="docs/icons/19-halloween-witch.png" width="48">   | `19-halloween-witch`  Witch         | 同上 |
| <img src="docs/icons/20-first-edition.png" width="48">     | `20-first-edition`  First Edition   | 早期用户专属，入口已过 |
| <img src="docs/icons/90-charm-ground.png" width="48">      | `90-charm-ground`  Charm            | 要和另一人互设 best friend |

这九个正常途径是走不通的，但启动时的判定第一句就是读 `appearance.appIcon.unlocked.<名字>`，命中就直接放行，上面的命令里那行 `-bool true` 就是干这个的。

前三条的依据是二进制里的 `One of three, for a post on X.` 和 `api/invites/post`。万圣节四条走 `halloweenAvailable(at:)` 的日期窗口。

## 说明

- 只在启动时校验，运行中改值界面不会变。
- `invite.joined` 启动后会被同步回真实值（我这是 0），所以不能直接双击图标开，要用上面的命令，每次冷启动重跑一遍。
- 解锁标记写在 `appearance.appIcon.unlocked.<名字>`，实测重启不会被清掉，写一次就一直有效。
- 不改包不重签名，只动 `~/Library/Preferences/dev.serafim.fast.plist`，不影响自动更新。
- 图片从 `/Applications/yab.app/Contents/Resources/AppIcons/*.icns` 导出，测试版本 0.51.0。

## 还原

```sh
osascript -e 'quit app "Yab"'; sleep 1; defaults write dev.serafim.fast appearance.appIcon -string original; open -a Yab
```

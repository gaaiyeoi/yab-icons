# Yab 图标

版本 **0.51.0**（2026-12-01），bundle id `dev.serafim.fast`。

改完要重启 Yab 才生效（`⌘Q`，关窗口不算退出）。

## 无门槛，直接可用

|     | 图标             |
| --- | ---------------- |
| <img src="docs/icons/01-prismatic-frost.png" width="48">  | `01-prismatic-frost`  Prismatic Frost |
| <img src="docs/icons/02-liquid-mercury.png" width="48">   | `02-liquid-mercury`  Liquid Mercury   |
| <img src="docs/icons/07-flat.png" width="48">             | `07-flat`  Flat                       |
| <img src="docs/icons/08-watercolor-glass.png" width="48"> | `08-watercolor-glass`  Watercolor Glass |

## 有好友门槛

启动时按 `invite.joined` 校验，够数才认。

|     | 图标                 | `invite.joined` |
| --- | -------------------- | --------------- |
| <img src="docs/icons/11-wax-seal.png" width="48">            | `11-wax-seal`  Wax Seal            | ≥ 1  |
| <img src="docs/icons/12-friendship-bracelet.png" width="48"> | `12-friendship-bracelet`  Friendship Bracelet | ≥ 3  |
| <img src="docs/icons/13-golden-ticket.png" width="48">       | `13-golden-ticket`  Golden Ticket  | ≥ 7  |
| <img src="docs/icons/14-yearbook.png" width="48">            | `14-yearbook`  Yearbook            | ≥ 10 |

## 解不开

好友数不管用，写进去下次启动会被打回 `original`。

|     | 图标                  | 原因                                            |
| --- | --------------------- | ----------------------------------------------- |
| <img src="docs/icons/04-prism-spectral.png" width="48">    | `04-prism-spectral`  Prism Spectral | 发帖奖励，服务端核对 X 链接        |
| <img src="docs/icons/06-ember.png" width="48">             | `06-ember`  Ember                   | 同上                              |
| <img src="docs/icons/15-arcade.png" width="48">            | `15-arcade`  Arcade                 | 同上                              |
| <img src="docs/icons/16-halloween-pumpkin.png" width="48"> | `16-halloween-pumpkin`  Pumpkin     | 万圣节限定，按日期窗口判定，12 月已过 |
| <img src="docs/icons/17-halloween-ghost.png" width="48">   | `17-halloween-ghost`  Ghost         | 同上                              |
| <img src="docs/icons/18-halloween-mummy.png" width="48">   | `18-halloween-mummy`  Mummy         | 同上                              |
| <img src="docs/icons/19-halloween-witch.png" width="48">   | `19-halloween-witch`  Witch         | 同上                              |
| <img src="docs/icons/20-first-edition.png" width="48">     | `20-first-edition`  First Edition   | 早期用户专属，入口已过            |
| <img src="docs/icons/90-charm-ground.png" width="48">      | `90-charm-ground`  Charm            | 要和另一人互设 best friend        |

前三条的依据是二进制里的 `One of three, for a post on X.` 和 `api/invites/post`，枚举下标没在汇编里对死。万圣节四条走 `halloweenAvailable(at:)` 的日期窗口。

## 用法

```sh
defaults write dev.serafim.fast appearance.appIcon -string 01-prismatic-frost
```

换哪个就把末尾换成表里的名字。

有好友门槛的四个，冷启动前要先把 `invite.joined` 写高（启动后会被同步回真实值，我这是 0）：

```sh
defaults write dev.serafim.fast invite.joined -int 20
defaults write dev.serafim.fast appearance.appIcon -string 13-golden-ticket
open -a Yab
```

懒得每次敲就存个脚本：

```sh
#!/bin/zsh
# ~/bin/yab，chmod +x
ICON="${1:-12-friendship-bracelet}"
osascript -e 'quit app "Yab"' 2>/dev/null
sleep 1
defaults write dev.serafim.fast invite.joined -int 20
defaults write dev.serafim.fast appearance.appIcon -string "$ICON"
open -a Yab
```

## 还原

```sh
defaults write dev.serafim.fast appearance.appIcon -string original
```

## 备注

- 只在启动时校验，运行中改值界面不会变。
- 图片从 `/Applications/yab.app/Contents/Resources/AppIcons/*.icns` 导出。
- 不改包不重签名，只动 `~/Library/Preferences/dev.serafim.fast.plist`。

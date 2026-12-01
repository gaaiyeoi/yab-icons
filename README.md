# Yab 图标

用 `defaults write` 换 Yab 的外观图标。

测试版本 **0.51.0**（2026-12-01），bundle id `dev.serafim.fast`。

跑完命令重启 Yab 才生效（`⌘Q`，关掉窗口不算退出）。

## 无门槛，直接写

|     | 图标            | 命令                                                                     |
| --- | --------------- | ------------------------------------------------------------------------ |
| <img src="docs/icons/01-prismatic-frost.png" width="48"> | Prismatic Frost | `defaults write dev.serafim.fast appearance.appIcon -string 01-prismatic-frost` |
| <img src="docs/icons/02-liquid-mercury.png" width="48">  | Liquid Mercury  | `defaults write dev.serafim.fast appearance.appIcon -string 02-liquid-mercury`  |
| <img src="docs/icons/07-flat.png" width="48">            | Flat            | `defaults write dev.serafim.fast appearance.appIcon -string 07-flat`            |
| <img src="docs/icons/08-watercolor-glass.png" width="48">| Watercolor Glass| `defaults write dev.serafim.fast appearance.appIcon -string 08-watercolor-glass`|

## 好友门槛

启动时按 `invite.joined` 校验，够数才认。

|     | 图标                | `invite.joined` |
| --- | ------------------- | --------------- |
| <img src="docs/icons/11-wax-seal.png" width="48">            | Wax Seal            | ≥ 1  |
| <img src="docs/icons/12-friendship-bracelet.png" width="48"> | Friendship Bracelet | ≥ 3  |
| <img src="docs/icons/13-golden-ticket.png" width="48">       | Golden Ticket       | ≥ 7  |
| <img src="docs/icons/14-yearbook.png" width="48">            | Yearbook            | ≥ 10 |

冷启动前把 `invite.joined` 写高，再写图标名：

```sh
defaults write dev.serafim.fast invite.joined -int 20
defaults write dev.serafim.fast appearance.appIcon -string 13-golden-ticket
open -a Yab
```

启动后同步会把 `invite.joined` 写回真实值（我这是 0），所以每回冷启动都得重来。嫌麻烦就存个脚本：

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

用法 `yab 13-golden-ticket`，不带参数默认手链。

## 写不进去的 9 个

好友数不管用，写进去下次启动会被打回 `original`。

|     | 图标                  | 原因                                                        |
| --- | --------------------- | ----------------------------------------------------------- |
| <img src="docs/icons/04-prism-spectral.png" width="48">     | Prism Spectral        | 发帖奖励，走 `api/invites/post`，服务端核对 X 链接          |
| <img src="docs/icons/06-ember.png" width="48">              | Ember                 | 同上                                                        |
| <img src="docs/icons/15-arcade.png" width="48">             | Arcade                | 同上                                                        |
| <img src="docs/icons/16-halloween-pumpkin.png" width="48">  | Pumpkin               | 万圣节限定，按日期窗口判定，12 月已过窗口                   |
| <img src="docs/icons/17-halloween-ghost.png" width="48">    | Ghost                 | 同上                                                        |
| <img src="docs/icons/18-halloween-mummy.png" width="48">    | Mummy                 | 同上                                                        |
| <img src="docs/icons/19-halloween-witch.png" width="48">    | Witch                 | 同上                                                        |
| <img src="docs/icons/20-first-edition.png" width="48">      | First Edition         | 早期用户专属，入口已过                                      |
| <img src="docs/icons/90-charm-ground.png" width="48">       | Charm                 | charm，要和另一人互设 best friend，好友计数不算             |

万圣节那 4 个的依据：`halloweenAvailable(at:)` 按日期窗口判断，`AppIconCatalog.halloween` 是 `(case - 7) < 4`。窗口外一律拒。

前三个的判定是从 `One of three, for a post on X.` 和 `api/invites/post` 推的，没在汇编里把枚举下标对死。

## 还原

```sh
defaults write dev.serafim.fast appearance.appIcon -string original
```

## 备注

- 只有启动时校验。运行中改 `appearance.appIcon`，界面不会变。
- 图片全部从 `/Applications/yab.app/Contents/Resources/AppIcons/*.icns` 导出，没有另外画。
- 不改包、不重签名，只动 `~/Library/Preferences/dev.serafim.fast.plist`。改 app 包会破坏签名，自动更新和系统权限都会出问题。

# Yab 换图标

Yab 的外观设置里有一排图标，除了默认的几个，剩下的都挂着锁，要拉朋友才能开。图标文件其实就躺在 app 包里，锁做在界面上。

Arc 很早就能用 `defaults write` 直接换，Yab 也吃这一套，只是它比 Arc 多一道启动校验：名字写对了、条件没到，下次启动会被打回 `original`。

这份记录是在 0.51.0 上试出来的，顺带把 17 个图标的资源名和样子留在这儿。

## 图标一览

| | | | |
|---|---|---|---|
| <img src="docs/icons/01-prismatic-frost.png" width="88"><br><sub><code>01-prismatic-frost</code></sub><br>Prismatic Frost | <img src="docs/icons/02-liquid-mercury.png" width="88"><br><sub><code>02-liquid-mercury</code></sub><br>Liquid Mercury | <img src="docs/icons/04-prism-spectral.png" width="88"><br><sub><code>04-prism-spectral</code></sub><br>Prism Spectral | <img src="docs/icons/06-ember.png" width="88"><br><sub><code>06-ember</code></sub><br>Ember |
| <img src="docs/icons/07-flat.png" width="88"><br><sub><code>07-flat</code></sub><br>Flat | <img src="docs/icons/08-watercolor-glass.png" width="88"><br><sub><code>08-watercolor-glass</code></sub><br>Watercolor Glass | <img src="docs/icons/11-wax-seal.png" width="88"><br><sub><code>11-wax-seal</code></sub><br>Wax Seal | <img src="docs/icons/12-friendship-bracelet.png" width="88"><br><sub><code>12-friendship-bracelet</code></sub><br>Friendship Bracelet |
| <img src="docs/icons/13-golden-ticket.png" width="88"><br><sub><code>13-golden-ticket</code></sub><br>Golden Ticket | <img src="docs/icons/14-yearbook.png" width="88"><br><sub><code>14-yearbook</code></sub><br>Yearbook | <img src="docs/icons/15-arcade.png" width="88"><br><sub><code>15-arcade</code></sub><br>Arcade | <img src="docs/icons/16-halloween-pumpkin.png" width="88"><br><sub><code>16-halloween-pumpkin</code></sub><br>Pumpkin |
| <img src="docs/icons/17-halloween-ghost.png" width="88"><br><sub><code>17-halloween-ghost</code></sub><br>Ghost | <img src="docs/icons/18-halloween-mummy.png" width="88"><br><sub><code>18-halloween-mummy</code></sub><br>Mummy | <img src="docs/icons/19-halloween-witch.png" width="88"><br><sub><code>19-halloween-witch</code></sub><br>Witch | <img src="docs/icons/20-first-edition.png" width="88"><br><sub><code>20-first-edition</code></sub><br>First Edition |
| <img src="docs/icons/90-charm-ground.png" width="88"><br><sub><code>90-charm-ground</code></sub><br>Charm |  |  |  |

上面这些图直接从 `/Applications/yab.app/Contents/Resources/AppIcons/*.icns` 导出来的，没有另外画。

## 锁是怎么判的

`AppIconCatalog` 里一共 17 个 rawValue，当前选中的图标存在 `appearance.appIcon`。带好友门槛的只有四个：

| 图标 | `invite.joined` 至少 |
|---|---|
| `11-wax-seal` | 1 |
| `12-friendship-bracelet` | 3 |
| `13-golden-ticket` | 7 |
| `14-yearbook` | 10 |

设置面板里那句 `From 3 friends. 0 of 3 so far.`，后半截就是 `invite.joined` 对上门槛，前半截是门槛本身。

## 用法

先退出 Yab（`⌘Q`，关窗口不算退出），然后：

```sh
defaults write dev.serafim.fast invite.joined -int 20
defaults write dev.serafim.fast appearance.appIcon -string "12-friendship-bracelet"
open -a Yab
```

第三行的图标名换成上面表格里任意一个。

## 两个坑

1. **只在启动时校验。** 运行中改 `appearance.appIcon`，界面不会立刻换；下次启动才按新名字走一遍校验。
2. **`invite.joined` 会自己变回去。** 启动后同步一下就被写回真实值（我这里是 0）。所以下次冷启动如果没重设，图标会被打回 `original`。不想每次都手动敲，就用下面的脚本开。

## 启动脚本

```sh
#!/bin/zsh
# 存成 ~/bin/yab，chmod +x，以后用它开 Yab
ICON="${1:-12-friendship-bracelet}"
osascript -e 'quit app "Yab"' 2>/dev/null
sleep 1
defaults write dev.serafim.fast invite.joined -int 20
defaults write dev.serafim.fast appearance.appIcon -string "$ICON"
open -a Yab
```

换图标就 `yab 13-golden-ticket`，不带参数默认手链。

## 还原

```sh
defaults write dev.serafim.fast appearance.appIcon -string original
```

## 为什么不改包

不用改二进制，也不用重签名。动 `/Applications/yab.app` 里的代码会破坏签名，后续自动更新和系统权限都会出问题。

这里改的全在 `~/Library/Preferences/dev.serafim.fast.plist` 一个文件里，App 更新覆盖的是 app 包，不碰这个文件。

## 验证记录

- 0.51.0，2026-12-01
- `invite.joined=20` + `appearance.appIcon=12-friendship-bracelet` 启动后，值保持手链，没被回退
- 紧接着把 `invite.joined` 留成 0 再启动一次，值被打回 `original`，和上面的判定对得上

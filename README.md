# Yab 换图标

Yab 的图标除了四个默认的，其余都要拉朋友或发帖才给用。名字就存在偏好里，写进去重启即可。

## 装一次

```sh
mkdir -p ~/.local/bin
cat > ~/.local/bin/yab <<'EOF'
#!/bin/sh
killall yab 2>/dev/null
sleep 1
defaults write dev.serafim.fast "appearance.appIcon.unlocked.$1" -bool true
defaults write dev.serafim.fast appearance.appIcon -string "$1"
open -a Yab
EOF
chmod +x ~/.local/bin/yab
```

## 命令

| 图标 | 命令 |
|---|---|
| <img src="docs/icons/01-prismatic-frost.png" width="40"> Prismatic Frost | `yab 01-prismatic-frost` |
| <img src="docs/icons/02-liquid-mercury.png" width="40"> Liquid Mercury | `yab 02-liquid-mercury` |
| <img src="docs/icons/04-prism-spectral.png" width="40"> Prism Spectral | `yab 04-prism-spectral` |
| <img src="docs/icons/06-ember.png" width="40"> Ember | `yab 06-ember` |
| <img src="docs/icons/07-flat.png" width="40"> Flat | `yab 07-flat` |
| <img src="docs/icons/08-watercolor-glass.png" width="40"> Watercolor Glass | `yab 08-watercolor-glass` |
| <img src="docs/icons/11-wax-seal.png" width="40"> Wax Seal | `yab 11-wax-seal` |
| <img src="docs/icons/12-friendship-bracelet.png" width="40"> Friendship Bracelet | `yab 12-friendship-bracelet` |
| <img src="docs/icons/13-golden-ticket.png" width="40"> Golden Ticket | `yab 13-golden-ticket` |
| <img src="docs/icons/14-yearbook.png" width="40"> Yearbook | `yab 14-yearbook` |
| <img src="docs/icons/15-arcade.png" width="40"> Arcade | `yab 15-arcade` |
| <img src="docs/icons/16-halloween-pumpkin.png" width="40"> Pumpkin | `yab 16-halloween-pumpkin` |
| <img src="docs/icons/17-halloween-ghost.png" width="40"> Ghost | `yab 17-halloween-ghost` |
| <img src="docs/icons/18-halloween-mummy.png" width="40"> Mummy | `yab 18-halloween-mummy` |
| <img src="docs/icons/19-halloween-witch.png" width="40"> Witch | `yab 19-halloween-witch` |
| <img src="docs/icons/20-first-edition.png" width="40"> First Edition | `yab 20-first-edition` |
| <img src="docs/icons/90-charm-ground.png" width="40"> Charm | 换不了，见下面 |

## 说明

- 脚本会先退 Yab，写偏好，再打开。图标只在启动时读一次，所以看效果得等它重新起来。
- `90-charm-ground` 用不了。它查的是 `invite.charm.left`、`invite.charm.right`、`invite.charm.apart`，这几个值每次启动都会被同步覆盖，没有真的互设 best friend 就会回到 `original`。
- 改的只有 `~/Library/Preferences/dev.serafim.fast.plist`，不碰 app 包，不影响自动更新。
- `~/.local/bin` 不在 `PATH` 的话，用全路径 `~/.local/bin/yab 07-flat`。

## 还原

```sh
yab original
```

## 备注

图片从 `/Applications/yab.app/Contents/Resources/AppIcons/*.icns` 导出，测试版本 0.51.0。

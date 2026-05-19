# ClassicGames

经典街机小游戏合集，使用纯 HTML5 + Canvas + JavaScript 实现，无需安装，直接在浏览器中运行。

## 游戏列表

| 游戏 | 目录 | 说明 |
|------|------|------|
| 坦克大战 | `battle-city/` | 经典FC坦克大战，支持玩家操控坦克消灭敌方坦克、保护基地 |
| 炸弹人 | `bomberman/` | 经典炸弹人游戏，放置炸弹炸开通道、消灭敌人 |
| 飞机射击 | `plane-shooter/` | 竖版飞行射击游戏，驾驶战机击落敌机、躲避子弹 |

## 如何运行

直接用浏览器打开对应游戏目录下的 `index.html` 文件即可开始游戏。

```bash
# 例如，打开坦克大战
open battle-city/index.html

# 或者启动一个本地静态服务器
npx serve .
```

## 技术栈

- HTML5 Canvas
- 原生 JavaScript（无框架依赖）
- CSS3

## License

[MIT](LICENSE)

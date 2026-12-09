# 方块街机 · Arcade in a Block

四个经典小游戏塞进一个 HTML 文件：**俄罗斯方块、贪吃蛇、2048、扫雷**。纯 Canvas + 原生 JavaScript，零依赖、零构建，双击就能玩。

最初是给 Minecraft Fabric 模组做的玩法与渲染原型：每个游戏的 `state / step / draw / key / click` 都彼此独立，可以直接对应模组里的 tick 与 Screen 渲染。

## 基于什么 / 实现了什么

**基于**：四款经典游戏的公开玩法规则——俄罗斯方块、贪吃蛇、2048、扫雷；实现只用 Canvas 2D + 原生 JavaScript，没有框架、图片、音频或外部 CDN。

**实现**：

- 单文件四合一，顶部 tab 切换；
- 统一游戏外壳：暂停 / 重开 / 最高分 / 状态栏；
- 四套独立游戏逻辑与输入（键盘 + 鼠标 + 2048 滑动）；
- 最高分写入 `localStorage`；
- 无构建步骤，可直接作为静态页或 GitHub Pages 部署。

## 玩

直接双击 `index.html`，或者用任意静态服务器打开：

```powershell
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

也可以直接开 GitHub Pages：仓库 Settings → Pages → Deploy from branch → `main` / root。入口已经是 `index.html`。

## 操作

| 游戏 | 操作 |
|---|---|
| 俄罗斯方块 | `←` `→` 移动，`↓` 加速下落，`↑` / `X` 旋转 |
| 贪吃蛇 | 方向键转向 |
| 2048 | 方向键滑动 |
| 扫雷 | 左键揭开，右键插旗，双击 / 中键快速展开 |
| 通用 | `P` 暂停 / 继续，右侧按钮重新开始 |

最高分存在 `localStorage`（键名 `arcade.best.<游戏名>`）。手机端可以用手指滑动操作（支持 swipe 的游戏）。

## 实现细节

- 单文件，约 680 行，CSS / JS 全内联；
- 固定 300×600 的 Canvas，逻辑坐标直接绘制，不依赖任何图片资源；
- 游戏外壳统一管理：切换、暂停、重开、最高分、状态栏；
- 每个游戏暴露 `init / lay / step / draw / key / click / swipe`，新增游戏只需要往 `shell.games` 里加一个对象；
- 配色和圆角卡片风格是照着 MC 模组 UI 做的原型，方便后续移植。

## 目录

```
index.html      游戏本体（入口）
```

## 引用与商标说明

- **俄罗斯方块 / Tetris**：玩法由 Alexey Pajitnov 于 1984 年设计；“Tetris”是 The Tetris Company 的商标。本项目是独立实现，不使用官方 logo、音乐或美术素材，与官方无关联。
- **2048**：由 Gabriele Cirulli 于 2014 年发布，原版代码为 MIT 许可（<https://github.com/gabrielecirulli/2048>）；本项目为独立实现，玩法相同。
- **贪吃蛇 / 扫雷**：通用玩法；本项目不使用微软扫雷的图标、音效等素材。
- 除上述玩法概念外，本仓库的 HTML / CSS / JS 为本项目实现，按 MIT 发布。

## License

MIT

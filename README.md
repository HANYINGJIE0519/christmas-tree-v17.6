# Christmas Tree · v17.6

一棵可以在 iPad 上用指尖把玩的 3D 粒子圣诞树。整页只有一个 `index.html`，零依赖、零外部素材，双击即可离线打开；也可以放在任何静态托管（GitHub Pages / 任意 CDN）上通过网址访问。

## 功能

- **3D 粒子圣诞树**：约 1400 颗发光灯点按黄金角螺旋铺满圆锥，外围缠 9 圈金色灯带，点缀 26 颗大彩球与旋转星芒树顶星。
- **触摸交互（iPad 友好）**
  - 单指拖动：旋转圣诞树（带惯性），上下拖动可轻微改变视角
  - 双指捏合：缩放画面
  - 轻点屏幕：绽放一簇星火 + 树顶星脉冲 + 风铃音效
- **底部按钮**
  - 音乐：WebAudio 实时合成的《Jingle Bells》铃声音乐（无需音频文件）
  - 下雪：切换大雪 / 微雪
  - 许愿：三颗流星划过夜空，愿望寄往星空
  - 全屏：支持全屏的浏览器直接全屏；iPad Safari 请用「添加到主屏幕」获得全屏体验
- **环境氛围**：闪烁星空、飘动光斑、远近两层 3D 雪花、雪地反光、暗角；自动适配竖屏 / 横屏与高分屏。

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 圣诞树全部页面（HTML + CSS + JS + Canvas 绘制，单文件自包含） |
| `manifest.webmanifest` | PWA 清单，支持“添加到主屏幕”后全屏启动 |
| `icon-180.png` / `icon-512.png` | 主屏幕图标（180 为 iPad/iPhone，512 为清单图标） |
| `README.md` | 本说明 |

## 在 iPad 上使用

**方式一：在线网址（推荐）**

1. 用 Safari 打开分享链接；
2. 点底部分享按钮 →「添加到主屏幕」→ 添加；
3. 从主屏幕图标启动即全屏运行，无需联网也能用（页面本身已完整内嵌）。

**方式二：本地文件**

把整个 `christmas-tree-v17.6` 文件夹存到 iPad「文件」App（例如通过 AirDrop），但 iOS 的「文件」预览对 Canvas 动画支持有限，仍推荐方式一。

## 部署到 GitHub Pages（网络可访问 GitHub 时）

1. 在 GitHub 新建公开仓库，例如 `christmas-tree-v17.6`；
2. 把本目录下所有文件推送到仓库 `main` 分支；
3. 仓库 **Settings → Pages → Build and deployment** 选择 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存；
4. 约 1 分钟后访问 `https://<你的用户名>.github.io/christmas-tree-v17.6/`。

## 自定义

- 标题文字：修改 `index.html` 中 `<h1>Merry Christmas</h1>` 与 `<p class="sub">圣诞快乐</p>`；
- 配色：`PAL` 数组为灯点调色板，`makeBall` 调用处为大彩球颜色；
- 树形：`buildTree()` 里的 `N`（主体灯点数）、`turns`（金色灯带圈数）、`ornaments` 数量；
- 自动旋转速度：`update()` 里的 `0.30`（弧度/秒）；
- 音乐：`MELODY` 数组为简谱序列，可替换为其他曲子。

---

版本：v17.6 · 纯前端单文件实现，无任何第三方依赖。

<div align="center">

<img src="assets/preview.jpg" alt="猫咪逐帧截图" width="720">

# 咪来舞一下 · Dancing Cat

**一只橘猫的炫舞舞台：方向键跟着鼓点踩，越准分越高。**

[![live](https://img.shields.io/badge/play-index.html-ff9f43?style=flat-square)](index.html)
[![3d](https://img.shields.io/badge/3D-version-1e90ff?style=flat-square)](3d.html)
[![sprite](https://img.shields.io/badge/sprite%20sheet-71%20frames%20%C2%B7%2010%C3%978-2ed573?style=flat-square)](assets/cat-dance-spritesheet.png)
[![license](https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square)](LICENSE)

[玩法](#玩法) · [两个版本](#两个版本) · [本地运行](#本地运行) · [技术实现](#技术实现) · [素材说明](#素材说明)

</div>

---

## 玩法

- `←` `↓` `↑` `→` 四个方向，对应四条轨道。
- 猫咪踏步到判定线时按下对应方向键：**Perfect / Great / Good / Miss** 四档判定。
- `Space` 开始或重新挑战，结算给出评级、最高连击和准确率。
- 曲目 128 BPM，约 131 秒。

判定窗口（毫秒）：Perfect ±55、Great ±110、Good ±170，超过 220 判 Miss。

## 两个版本

| | `index.html` | `3d.html` |
| --- | --- | --- |
| 画面 | 2D 序列帧，精灵图逐帧播放 | Three.js 场景 + 程序化猫咪 |
| 素材 | `cat-dance-spritesheet.png` + `cat-dance-music-full.webm` | 无外部素材，音效用 Web Audio 合成 |
| 依赖 | 无，单文件 | Three.js r128（CDN） |
| 适合 | 直接开、分享、二次改帧组 | 看 3D 舞台效果 |

另有 `workflow.html`：把任意视频转成「精灵图 + 音频」的浏览器端工具，也是这套素材的制作过程记录。

## 本地运行

直接双击 `index.html` 即可（音频与图片都是相对路径，`file://` 也能播）。

想用本地服务器：

```bash
# 任选其一
python -m http.server 8000
npx serve .
```

然后打开 <http://localhost:8000>。

> 首次进入需要点「开始跳舞」——浏览器自动播放策略要求用户手势后才能出声。

## 技术实现

**精灵图**：`assets/cat-dance-spritesheet.png`，7480×3912，10 列 × 8 行，共 71 帧有效画面，单帧 748×489。

**帧组**：按动作把 71 帧切成 5 组，按键时切组、松开回 idle：

```js
const FRAME_GROUPS = {
  idle:  [0..15],                 // 点头循环
  left:  [16,17,18,19, 37..43, 57,58],
  right: [20,21,22, 25, 50, 60,61],
  up:    [23,24, 29,30, 53,54,55, 59, 62,63],
  down:  [37..43],                // 左倾大组
};
```

**播放**：`drawImage` 按 `(i % cols, floor(i / cols))` 取格，10fps 逐帧；时间步用 `dt` 累加，不跟 `requestAnimationFrame` 的 60Hz 硬绑。

**节奏**：音符按 BPM 生成下落时间，命中判定只用「按键时间 − 判定线时间」的差值，和渲染帧率解耦。

## 素材说明

- 精灵图与音乐提取自用户提供的猫咪跳舞视频，仅用于演示与学习；**画面与音频版权归原视频作者**。
- 代码部分以 MIT 协议开源，可自由修改、二次创作。
- 如果要商用，请自行替换素材或取得原作者授权。

## 目录

```
dancing-cat/
├── index.html                        2D 节奏游戏（主入口）
├── 3d.html                           Three.js 版本
├── workflow.html                     视频 → 精灵图 + 音频 的浏览器工具
├── assets/
│   ├── cat-dance-spritesheet.png     精灵图 10×8 / 71 帧
│   ├── cat-dance-music-full.webm     背景音乐
│   └── preview.jpg                   逐帧截图
├── LICENSE
└── README.md
```

## License

代码 [MIT](LICENSE)；素材版权见[素材说明](#素材说明)。

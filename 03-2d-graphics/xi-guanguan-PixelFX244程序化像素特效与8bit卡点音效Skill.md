# PixelFX 244 程序化像素特效与 8-bit 卡点音效接入 Skill

> **这是什么**：整合 `patch-gg/pixelfx`（244 种零 PNG 纯代码像素特效）与 `winkidney/pixelfx-godot`（179 套专属 8-bit 配套音效 / 772 分段音轨）的跨引擎与 H5 实战接入指南，重点解决演武前摇卡点同步与 NES 8-bit 尾音电流降噪问题。
>
> **原作者**：patch-gg / winkidney（蒸馏与 H5 实机联调：xi-guanguan）
> **推荐度**：L1（244 套特效渲染、精灵图导出、t=0 卡点同步与 2.4kHz 去电流总线均已实机验证通过）
> **适用场景**：像素风 H5 游戏、独立游戏原型、快速批量生成可换色透明序列帧图集（Godot / Unity / UrhoX / Phaser），以及需要配套 8-bit 音效同步触发的项目。

---

## 一、两套开源仓库的能力边界

| 仓库 | 协议 | 核心资产 | 适用定位 |
|---|---|---|---|
| [`patch-gg/pixelfx`](https://github.com/patch-gg/pixelfx) | MIT | 244 个纯 JS 代码像素特效（21 大类，零静态 PNG），含 12 套带小人起手/顿帧/击退演武的连招 `moves` | H5 实时代码运行，或一键导出透明 PNG Sprite Sheet + Aseprite JSON 给任意游戏引擎 |
| [`winkidney/pixelfx-godot`](https://github.com/winkidney/pixelfx-godot) | MIT | 基于 `pixelfx` 补全的 8-bit 配套音效（**179 套专属音效 / 772 个 `.ogg` 分段音轨** + Python 合成配方 `port/sfx/synth.py`） | 直接复用现成 `.ogg` 到 H5/Godot/Unity，或按配方定制新 8-bit 音效 |

> **关键认知（防踩坑）**：244 个特效中，原仓库 `index.json` **刻意将 65 个纯待机/发光装饰特效设为静音**（如 `scifi/teleporter-pad`、`fire/torch`、`arcane/arcane-orb`）。接入时**严禁用同分类其他音效强行凑数回退**，否则会出现不同特效反复播同一个声音的严重割裂感。

---

## 二、PixelFX H5 实时渲染与多引擎导出

### 1. H5 / Canvas 核心渲染管线

```js
import { createFrame, clearFrame, createFx, createAct, composite } from "./src/core/index.js";
import * as swordCombo from "./src/fx/moves/sword-combo.js";

const frame = createFrame(160, 100);
const img = ctx.createImageData(160, 100);

// 仅播纯特效用 createFx；需要带演武小人、顿帧与震屏用 createAct
const inst = createAct(swordCombo, {
  x: 64,
  y: 78,
  flip: false,
  // 任意特效无需改源码，传 6 阶从暗到亮色盘即可换色（如火焰变幽蓝鬼火）
  palette: ["#0d1326", "#1b3366", "#2c68b8", "#58b8f0", "#b8f2ff", "#ffffff"],
});

function renderStep(dt) {
  inst.update(dt);
  clearFrame(frame);
  inst.draw(frame); // { body: false, target: false } 可关闭演武小人与稻草人
  composite(frame, img.data, bgBuffer);
  const [sx, sy] = inst.shake;
  ctx.putImageData(img, sx, sy); // CSS 需加 image-rendering: pixelated
}
```

### 2. 导出给 Godot / Unity / UrhoX（精灵图集）

```bash
# 导出单个特效透明 PNG 精灵图集 + Aseprite JSON
node tools/render.mjs ice/frost-nova --sheet

# 带自定义色盘导出 GIF 预览
node tools/render.mjs fire/torch --gif --opts '{"palette":["#102","#215","#43a","#8cf","#cff","#fff"]}'

# 批量导出全部 244 个特效到 sheets/
node tools/sheets.mjs
```

### 3. H5 离线预览打包规范

直接用 `<script type="module">` 会触发 244+ 次离散模块加载，在 `file://` 或 IDE 侧边预览面板中极易因 CORS/加载限制导致整页脚本失效。交付离线 H5 时统一打成单文件 IIFE：

```bash
npx --yes esbuild app.js --bundle --format=iife --minify --outfile=app.bundle.js
```

---

## 三、8-bit 配套音效实机两大核心问题与解法

### 问题 1：演武特效与音效总是抢跑半秒、卡不上点

- **根因**：`winkidney/pixelfx-godot` 所有 `full.ogg` 的节拍均以 **特效时钟 `t = 0`** 为起点编排（并已计入 `hit-stop` 顿帧偏移）；但 `createAct` 开启演武小人时，时钟从负数前摇（如 `t = -0.55s`）开始走，直到 `t >= 0` 才真正触发 `fx.update()`。若点击时立即播音频，声音必然提前半秒抢跑。
- **标准解法（`t = 0` 跨越点火器）**：

```js
// 在动画主循环中监听时钟跨越 t = 0 的精确帧
const prevT = this.inst.t ?? 0;
this.inst.update(step);
const curT = this.inst.t ?? 0;

if (this.audioArmed && !this.sfxFired && prevT < 0 && curT >= 0) {
  this.sfxFired = true;
  this.audioArmed = false;
  playExactOgg(fx.id, "full.ogg"); // 在挥刀/出招帧精确点火
}
```

> 进阶用法：若游戏自身控制前摇/命中/结束时机，不要播整段 `full.ogg`，直接按 `index.json` 里的 `phases` 分段触发对应目录的 `start.ogg` / `body.ogg` / `hit.ogg` / `release.ogg` / `tail.ogg`。

### 问题 2：8-bit 播放后高频滋滋电流声过重

- **根因**：
  1. 原仓库 `synth.py` 为还原 1983 年 NES APU，直接输出**未滤波的 1-bit LFSR 满幅方波噪声**与 **60Hz 16 级硬阶梯包络（`steps()`）**；
  2. **常见错误**：在 Web Audio 播放总线里挂 `DynamicsCompressor`（压限器）或每次新建 `createMediaElementSource(new Audio())` 不释放——压限器的自动增益会把尾音安静段的 4-bit 量化底噪猛拉上来，听感变成明显的“播完后持续电流声”。
- **实机验证过的去电流柔化总线（零压限、单一复用 `<audio>`）**：

```js
// 复用单一 Audio 元素 + 100Hz 高通去 60Hz 阶梯嗡声 + 双阶 2400Hz 低通切掉 LFSR 电流滋滋声
const audioEl = new Audio();
const ctx = new (window.AudioContext || window.webkitAudioContext)();
const src = ctx.createMediaElementSource(audioEl);

const hp = ctx.createBiquadFilter();
hp.type = "highpass";
hp.frequency.value = 100;

const lp1 = ctx.createBiquadFilter();
lp1.type = "lowpass";
lp1.frequency.value = 2400;
lp1.Q.value = 0.707;

const lp2 = ctx.createBiquadFilter();
lp2.type = "lowpass";
lp2.frequency.value = 2400;
lp2.Q.value = 0.707;

const out = ctx.createGain();
out.gain.value = 0.9;

// 严禁在此链中串入 DynamicsCompressor
src.connect(hp);
hp.connect(lp1);
lp1.connect(lp2);
lp2.connect(out);
out.connect(ctx.destination);
```

---

## 四、选型速查建议

- **像素风游戏直接落地**：`patch-gg/pixelfx`（特效）+ `winkidney/pixelfx-godot` 179 套专属 `.ogg` + 上述 `t = 0` 卡点与 `2.4kHz` 去电流总线。
- **非像素/写实商业质感游戏音效**：不要强行魔改 8-bit 或纯手写 Web Audio 拟音，直接转用真实 CC0 实地录音 + 合成器分层的 [`owoevan-dev/sfx-skill`](https://github.com/owoevan-dev/sfx-skill)。

---

*素材来源：[`patch-gg/pixelfx`](https://github.com/patch-gg/pixelfx)（MIT）、[`winkidney/pixelfx-godot`](https://github.com/winkidney/pixelfx-godot)（MIT）及本机 H5 实机联调验收*
*蒸馏日期：2026-12-11*

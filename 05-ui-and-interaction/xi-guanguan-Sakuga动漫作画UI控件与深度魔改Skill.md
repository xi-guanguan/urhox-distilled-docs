# Sakuga VFX 动漫作画级 UI 控件与深度魔改 Skill

> **这是什么**：基于开源项目 `finktheartist/sakuga-vfx`（MIT）提炼的 Web / H5 动漫打击感 UI 控件接入、自制与深度风格魔改可执行 Skill。
>
> **原作者**：finktheartist（蒸馏与实机魔改验证：xi-guanguan）
> **推荐度**：L1（零依赖单文件实机验证通过，支持三层换肤与自定义 Canvas 大招注入）
> **适用场景**：需要给 Web / H5 游戏 UI、互动工具、活动页或二次元风格界面赋予高打击感（挤压回弹、手绘烟雾/星爆/斩击、单帧反色冲击帧、漫画拟声字）的任意项目。

---

## 一、核心架构与设计定位

`Sakuga VFX` 不是传统 CSS 动效库，而是**「平时极简静止、交互瞬间触发日漫原画（Sakuga）级打击感」**的 Web Component 套件：

1. **零依赖单文件**：每个控件是一个独立 `.js`（非 ES Module），内嵌共享核心 `core.js`。页面加载的第一个控件会初始化 `window.SakugaFX`，后续控件自动复用同一个全局顶层透明 `<canvas class="sakuga-fx">` 与统一时钟循环，特效可自由飞出控件边界。
2. **原生控件语义不丢失**：底层仍是真实 `<button>` / `<input>` / `role="switch"`，支持键盘焦点、表单 `FormData` 与 `prefers-reduced-motion` 自动降级。
3. **开源地址**：`https://github.com/finktheartist/sakuga-vfx`（在线画廊 `https://sakuga-vfx.vercel.app`）

---

## 二、作画级 UI 的 9 条铁律（自制与魔改必守）

AI 在接入、修改或照此风格新建控件时，必须遵守原仓验证过的 9 条作画纪律：

1. **双色调 + 描边（Two tones and a line）**：每个手绘形状只用「亮部平涂 + 阴影平涂 + 描边」，**不用渐变和模糊**（除非明确魔改为霓虹/咒术发光流派）。
2. **靠缩放/变细退场，不靠透明度淡出**：烟雾、星爆、碎屑离场时通过缩小或线宽归零消失，不改 `globalAlpha`（避免廉价塑料感）。
3. **挤压保持体积守恒**：高度压扁到 `y` 时，宽度按 `(1 + (1 - y) * wide)` 横向撑开；拉伸时反向变细。
4. **手控元素用弹簧物理，不用固定缓动**：用 `new Spring(x, k, d)` 驱动位移和形变，拉伸幅度随速度动态变化（快拖产生残影与积雨云，慢拖保持克制）。
5. **交互前完全静止**：无待机动画、无多余常驻特效，只在按下、松手、落地或状态切换瞬间爆发。
6. **一次交互最多 1 个漫画拟声字**：落在命中帧（Hit beat）上，原版内置 6 个矢量追踪字效：`ドン`（重击）、`カチッ`（轻点）、`シュッ`（疾风）、`ポン`（弹出）、`ズザッ`（急停斩击）、`ゴゴゴゴ`（蓄力隆隆）。
7. **状态立即生效，特效仅作装饰**：业务状态不可依赖动画播完才更新，关闭动效时控件必须 100% 正常可用。
8. **用共享时钟 `later(ms, fn)` 代替 `setTimeout`**：确保调试工具可逐帧步进抽帧检查。
9. **复杂手绘帧优先「生图对齐序列帧」**：例如 `<sakuga-toggle>` 的水花漫灌效果，是 43 帧生图对齐打包进单文件按 30fps 播放（代码强行模拟流体远不如手绘帧自然）。

---

## 三、11 个原版单文件控件速查表

> **加载铁律**：必须使用普通 `<script src="...">` 标签加载，**不要**加 `type="module"`，也不要拆分单文件。

| 控件标签 | 脚本路径 | 打击演出特色 | 核心属性 / 事件 / 方法 |
|---|---|---|---|
| `<sakuga-button>` | `button/button.js` | 按下压扁，松手单帧反色 + 星爆 + 烟云 + `ドン!` | `variant="secondary"`；事件 `click`；调用 `el.done()` 落上完成对勾 |
| `<sakuga-toggle>` | `toggle/toggle.js` | 43 帧手绘动画：残影滑行撞击溅水花 + 漫灌轨道 | `label`、`el.checked`；事件 `change` |
| `<sakuga-slider>` | `slider/slider.js` | 快拖水滴拉伸 + 积雨云拖尾，松手甩出月牙刃 | `value` / `min` / `max` / `step` / `unit` / `label`；事件 `input` / `change` |
| `<sakuga-checkbox>` | `checkbox/checkbox.js` | 双月牙环绕斩击 + 水晶飞溅 + 自绘对勾 + `ズザッ` | `el.checked`；事件 `change` |
| `<sakuga-radio>` | `radio/radio.js` | 圆点弹簧切入 + 扇形楔块 + 空心 `ポン` | 子项 `<option value="..." selected>`；`el.value`；事件 `change` |
| `<sakuga-input>` | `input/input.js` | 每次敲键在光标处踢起一团灰尘 | `label` / `placeholder` / `el.value`；事件 `input` / `change` |
| `<sakuga-tabs>` | `tabs/tabs.js` | 标签滑块拉伸横移 + 落地烟尘楔块 | 子项 `<option>`；事件 `change`（`e.detail`: `index, value, label`） |
| `<sakuga-progress>` | `progress/progress.js` | 前沿顶雷雨云 + 悬浮碎石 `ゴゴゴゴ`，满格爆发 `ドン!` | `el.set(0..1)`、`el.reset()`；满格触发一次 `sakuga:done` |
| `<sakuga-rating>` | `rating/rating.js` | 星星依次弹跳点亮，点满 5 星高能爆发 | `el.value`（0..5）；事件 `change` |
| `<sakuga-toast>` | `toast/toast.js` | 高速残影切入 + 扬尘急停 `ズザッ` + 缩放退场 | `el.show("文案")`、`el.hide()`、`duration` 属性 |
| `<sakuga-tooltip>` | `tooltip/tooltip.js` | 漫画对话气泡弹出 + 烟泡 + `カチッ` | `text="提示语"`；悬停/聚焦/点击打开，Esc 关闭 |

---

## 四、三层深度魔改范式（含五条悟风格实测代码）

原仓架构天然支持从「浅换肤」到「自定义必杀技大招」的三层深度魔改，无需改动原版控件源码。

### 第一层：CSS 变量换肤（改变控件本体）

原版通过 `:where(:root)` 声明极低优先级变量，页面只需在 `:root` 或特定主题类覆盖 `--sk-*` 即可生效：

```css
/* 核心可调 CSS 变量 */
:root {
  --sk-card: #101324;      /* 控件底色 */
  --sk-ink: #e0f2fe;       /* 主文字与边框线色 */
  --sk-pri: #9333ea;       /* 主强调色 */
  --sk-acc: #38bdf8;       /* 冲击针刺/进度填充色 */
  --sk-soft: #6d28d9;      /* 漫画硬阴影色 */
  --sk-on-pri: #ffffff;    /* 主色上的反白字 */
  --sk-r: 15px;            /* 圆角 */
  --sk-bw: 3.2px;          /* 漫画描边粗细 */
}
```

### 第二层：运行时改写 `window.SakugaFX.P`（同步改变全部手绘 Canvas 特效配色）

只改 CSS 变量只会换控件外壳，Canvas 上的烟雾、星爆、碎片、拟声字仍会保持原版白紫配色。因为 `window.SakugaFX.P` 已原生暴露，运行时 `Object.assign` 即可让**全部 11 个原版控件的画布特效瞬间换画风**：

```js
// 实机验证过的「五条悟 · 虚式茈」暗黑领域画布调色板
Object.assign(window.SakugaFX.P, {
  fill: "#e0f2fe",               // 烟云/星爆亮部：六眼冰蓝白
  shade: "#7c3aed",              // 阴影平涂：虚式茈暗紫
  line: "#38bdf8",               // 描边线：苍蓝荧光
  accent: "#d946ef",             // 冲击针刺与高光：茈紫电光
  ink: "#090b16",                // 深空底墨
  sfx: ["#c084fc", "#090b16"],   // 漫画拟声字 [填充色, 描边色]
});
```

### 第三层：用 `window.SakugaFX.persist()` 向共享画布注入自定义大招特效

`window.SakugaFX` 暴露了共享绘制层 `persist(drawFn)` 与画布上下文 `SakugaFX.g`（已自动处理 `dpr` 与页面滚动坐标 `scrollX / scrollY`）。直接封装一个定时清理函数即可在任意坐标叠加自定义动漫演出：

```js
// 通用注入器：在原版 SakugaFX 共享画布上运行 life 秒的自定义特效
function addCanvasFx(life, drawFn) {
  const S = window.SakugaFX;
  if (!S || !S.persist) return;
  const handle = S.persist((_k, t) => {
    const k = Math.min(1, t / life);
    drawFn(S.g, k, t);
    if (t >= life) handle.dead = true;
  });
}
```

**三段式大招编排范式（以实测的「五条悟 · 虚式茈」为例）**：
1. **蓄力阶段（`0 ~ 0.36`）**：左右「蒼」蓝球与「赫」红球按螺旋轨迹高速拉近合拢；
2. **单帧反色冲击帧 Hitstop（`0.36 ~ 0.42`）**：全屏暗紫遮罩 + 白热核心 + 横向紫电裂光，制造动画电影级顿帧冲击；
3. **爆发与退场（`0.42 ~ 1.0`）**：双层冲击波环（茈紫 + 苍蓝）+ 10 道折线空间裂纹 + 径向能量核收缩退场 + 倾斜漫画大字 `虚式・茈!!`。

**原版核心内置绘图原语（可直接复用拼装新控件）**：
- 物理：`new SakugaFX.Spring(x, k, d)`、`SakugaFX.squashy(el, { low, wide })`
- 坐标与时钟：`SakugaFX.at(el, fx, fy)`、`SakugaFX.later(ms, fn)`
- 特效：`burst`（星爆）、`puff`（烟团）、`donut`（烟环）、`shards`（晶体碎屑）、`slash`（月牙斩）、`lines`（速度线）、`ticks`（楔形冲击）、`ring`、`splash`、`kira`（闪星）、`wob`（颤抖线）、`sfx(word, x, y, opts)`。

---

## 五、实机接入防坑清单

1. **切 Tab / 隐藏视图时重置 `<sakuga-progress>`**：`SakugaFX` 顶层画布是 `position: fixed; z-index: 2147483000`。若进度条处于蓄力中直接隐藏所在面板，雷雨云与 `ゴゴゴゴ` 会留在其他页签上；切换页面时务必调用 `progressEl.reset()`。
2. **不要把组件与 `type="module"` 混绑导致预览失效**：离线 `file://` 或 IDE 侧边预览面板（如 `h5-preview`）常拦截跨文件 ES Module。原版控件坚持普通 `<script src>`；若业务代码引入了其他 ESM 库，用 `esbuild app.js --bundle --format=iife --outfile=app.bundle.js` 打包为单文件普通脚本引入。
3. **交互验收不能只看无报错**：参考原仓 `look.mjs` 思路，至少检查「按住压扁帧 → 松手冲击帧 → 退场收尾帧」三帧，确认拟声字不遮挡按钮核心文字、桌面端与 390px 移动端均无横向溢出。

---

*素材来源：[`finktheartist/sakuga-vfx`](https://github.com/finktheartist/sakuga-vfx)（MIT）源码、`skills/sakuga-vfx/SKILL.md` 及本机 H5 实机魔改验收台（含五条悟风格实测）*
*蒸馏日期：2026-12-11*

# UrhoX Distilled Docs

TapTap Maker / UrhoX 引擎社区知识蒸馏库。

将论坛帖子、开发经验、技术方案提炼为结构化 Markdown，供开发者快速查阅。

## 目录结构

| 目录 | 内容 | 篇数 |
|------|------|------|
| `01-multiplayer/` | 服务器架构、联机通信、房间匹配、数据同步 | 18 |
| `02-cloud-and-storage/` | 云存档 (clientCloud/serverCloud)、排行榜、防篡改、数据迁移、冲突分级、未知写恢复 | 15 |
| `03-2d-graphics/` | 精灵动画、骨骼动画 (Spine/DragonBones)、瓦片地图、2D 光照、序列帧管线、sprite-gen MCP 四层分工、PixelFX 像素特效与音效 | 41 |
| `04-3d-graphics/` | CustomGeometry、模型导入 (GLB/FBX)、PBR 材质、场景优化 | 13 |
| `05-ui-and-interaction/` | Yoga Flexbox 布局、NanoVG 渲染、响应式适配、平台检测、安全区、UI 组件开发、Maker生图加载页、Godot 富文本内联图标、Sakuga 动漫作画控件 | 27 |
| `06-gameplay-systems/` | 广告变现设计、SDK 防护、异常恢复、统计口径、监控系统与兑换码 | 7 |
| `07-game-design/` | GDD 工作流、难度与心流、经济系统、关卡设计、数值设计、增量游戏、品质评估与创意方法 | 14 |
| `08-ai-workflow/` | Skill 体系、记忆系统、Prompt 工程、成本优化、语音设计、LLM 接入、Maker物料生成 | 40 |
| `09-engineering/` | 性能优化、Bug 排查、热更新、事件陷阱、长线模拟、验收集成、H5交付 | 17 |

**总计 195 篇**（不含本 README；ZIP 包及旁注登记不计入主体篇数）。

## 实战方法论

- [xi-guanguan：Sakuga VFX 动漫作画级 UI 控件与深度魔改 Skill](05-ui-and-interaction/xi-guanguan-Sakuga动漫作画UI控件与深度魔改Skill.md) — 11 个零依赖单文件漫画控件、作画 9 条铁律、三层魔改范式（CSS 变量 / `SakugaFX.P` 画布配色 / `persist()` 注入五条悟·虚式茈大招）与离线预览防坑（L1）

- [xi-guanguan：PixelFX 244 程序化像素特效与 8-bit 卡点音效 Skill](03-2d-graphics/xi-guanguan-PixelFX244程序化像素特效与8bit卡点音效Skill.md) — 244 纯代码像素特效渲染与图集导出、179 专属音轨与 65 原设静音边界、`t=0` 演武前摇同步卡点与 2.4kHz 无压限去电流总线（L1）

- [未标注：Godot 富文本内联图标与词缀标识规范](05-ui-and-interaction/未标注-Godot富文本内联图标与词缀标识规范.md) — 语义图标、27 种配色、纯文本配置、长词匹配、BBCode 转义、面板自适应；附效果图（L2）

- [未标注：激励视频广告异常恢复与埋点口径指南](06-gameplay-systems/未标注-激励视频广告异常恢复与埋点口径指南.md) — 请求受理、焦点与超时恢复、尽力补发、正常成功/免费/补偿分流、GM 身份与统计口径（L2）

- [xi-guanguan：TapTap H5 兑换码配置与交付 Skill](06-gameplay-systems/taptap-h5-gift-codes/SKILL.md) — 区分平台补库存、派发和客户端接入，校验核销、发奖与重载；附[《掌柜请留步》实践](06-gameplay-systems/taptap-h5-gift-codes/references/inn-h5-case.md)（L2）。

- [未标注：TapTap 单机客户端云存档修复与迁移指南](02-cloud-and-storage/未标注-TapTap单机客户端云存档修复与迁移指南.md) — 身份与昵称隔离、异步深快照、未知写恢复、两银行 journal；增补本机 v2、同基线对账残留冲突修复、广告/后台检查点及跨重启边界，并整合同主题方案的适用差异（L2）

- [xi-guanguan：TapTap全品类物料生成Skill](08-ai-workflow/xi-guanguan-TapTap全品类物料生成Skill.md) — Maker优先的整套物料流程；本轮补强获准本地后期、AI＋实机宣传片/纯实机双轨、逐张逐镜验收与草稿回读；单页全文与[综合Skill](08-ai-workflow/taptap-material-production/SKILL.md)、[双视频Skill](08-ai-workflow/taptap-gameplay-video/SKILL.md)同步（L2）
  - [素材增强 Skill](08-ai-workflow/taptap-material-enhancement/SKILL.md) · [公开素材参考](08-ai-workflow/taptap-material-enhancement/references/visual-cases.md)：参考职责、复用与重构、成品对照和跨题材迁移。

- [节拍前夜：移动平台检测与响应式适配方法论](05-ui-and-interaction/节拍前夜-移动平台检测与响应式适配方法论.md) — 平台身份、布局模式、输入能力分离，含缓存生命周期与实机验证矩阵（L2）

- [TapTap 开发者中心运营 Skill](08-ai-workflow/taptap-developer-center-ops/SKILL.md) — 跨厂商核对应用与版本，办理资质备案、提审与定时发布、新版本预约、公告及平台开发者活动。起步见[新设备与入口](08-ai-workflow/taptap-developer-center-ops/references/setup.md)。

## 游戏开发实战 Skill

以下四篇均有单页完整学习版和配套可安装Skill，供网页助手或本地Agent按需使用（L2）：

- [Maker生图加载界面设计与落地](05-ui-and-interaction/xi-guanguan-Maker生图加载界面设计与落地Skill.md) — 参考驱动生图、完整概念、独立组件、真实进度与多尺寸接入
- [长线经营加速模拟与进度验证](09-engineering/xi-guanguan-长线经营加速模拟Skill.md) — 独立业务时钟、CPU背压、正常规则策略、预算、日志与复现
- [游戏验收页面与真实游戏集成](09-engineering/xi-guanguan-游戏验收页面集成Skill.md) — 受限桥接、测试档隔离、构建身份、证据分层与玩家包剔除
- [TapTap H5打包、SDK与CLI交付](09-engineering/xi-guanguan-TapTap-H5打包与SDK-CLI交付Skill.md) — 构建/资源审计、宿主异步恢复、精确包体上传、测试码与发布停点

配套分文件不重复计入主体篇数。制作物料另见[TapTap全品类物料生成Skill](08-ai-workflow/xi-guanguan-TapTap全品类物料生成Skill.md)。

## 文档来源

所有文档从以下渠道蒸馏而来：

- TapTap Maker 开发者论坛帖子
- 开发者实战经验总结
- 引擎深度使用案例
- AI 辅助开发工作流实践

每篇文档标注原始作者（文件名前缀）和推荐等级（L1 生产可用 / L2 参考 / L3 需谨慎）。

## 同主题文档对比

以下主题存在多篇不同作者的文档，已在各文件内标注对比分析：

| 主题 | 相关文档数 | 说明 |
|------|-----------|------|
| 云存档系统设计 | 6 | clientCloud/serverCloud 不同实现策略，含本地/云端冲突分级与未知写恢复 |
| 多人联机架构 | 5 | 从 2 人到 100 人不同规模的技术选型 |
| 2D 瓦片地图 | 6 | 有限/无限地图、等距/正交、自动图块等变体 |
| Spine 骨骼动画 | 3 | 不同版本运行时的适配策略 |
| UI 响应式布局 | 4 | Yoga/NanoVG/UIScaler 三种方案对比 |
| AI Skill 管理 | 5 | 从单 Skill 到多 Skill 协作的演进 |
| 记忆系统 | 4 | 文件化记忆、跨项目随行记忆与向量记忆等不同实现思路 |
| LLM 游戏接入 | 3 | 双模型架构、成本控制、角色控制 |

## 命名规范

```
[作者]-[主题描述].md
```

- 作者名取论坛 ID 或笔名
- 主题描述用中文，简明扼要
- 子目录用于有多文件依赖的复杂 Skill（如 CV 配音专家）

## 贡献规范

### Commit Message

```
<type>: <简要描述>
```

| type | 用途 |
|------|------|
| `feat` | 新增蒸馏文档 |
| `refactor` | 重分类、重组织 |
| `fix` | 修正内容错误 |
| `docs` | README / 索引更新 |
| `chore` | 配置、工具链 |

描述不超过 50 字，中文，不加句号。

### 禁止

- 省略号、语气词、emoji
- 无意义细节（"调整了文件"）
- 英文 commit message（本仓库统一中文）

## 蒸馏工作流

详见根目录 `蒸馏工作流(meta).md`。

两阶段流程：
1. **批量导入** — 原始素材转为 Skill 格式 Markdown，平铺保存
2. **分类整理** — 同主题文档归入子目录，补充对比分析段

## License

本仓库内容为社区知识提炼，仅供 TapTap Maker / UrhoX 开发者学习参考。

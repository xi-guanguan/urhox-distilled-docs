# Godot 富文本内联图标与词缀标识规范

> **这是什么**：将说明文案中的机制词渲染成“内联小图标 + 语义色文字 + 可选下划线”的制作与接入流程，覆盖图标、配色、纯文本配置、关键词匹配、Godot 富文本及面板自适应。
>
> **原作者**：原素材未署名；用户提供《词缀内联图标规范.md》及效果截图，xi-guanguan 提交入库，Codex 整理。
> **推荐度**：L2（参考学习）。截图可用于外观参照；本次核对 Godot 4.4 官方文档与解析器，示例另行进行语法检查，但没有取得源项目、27 张图标或完成 Godot 真机运行与导出验证。
> **适用场景**：Godot 4.x 的装备、材料、卡牌、技能说明等需要快速扫读关键词的 UI。其他引擎可复用语义注册表与视觉规范，需另接其排版接口。
>
> **同类对比**：
> - **特色**：补充[大卡悬浮浮窗](浠涫-杀戮尖塔风格大卡悬浮浮窗.md)和[字体系统实时编辑](浠涫-字体系统实时编辑.md)没有展开的“句子内部图标与关键词”处理；下方 GDScript 仅适用于 Godot，不是 UrhoX / NanoVG 接口。
> - **优点**：策划数据保持自然语言，通过一份注册表统一图标与颜色；保留完整格式化示例、27 种来源配色和实际外观参照。
> - **缺点**：自动字符串匹配不理解词义，图片和文字不保证永不分行；字体、主题、窄屏、资源导入与导出包仍需目标项目验证。
>
> **蒸馏日期**：2026-12-03。

---

## 1. 目标效果与可以直接使用的任务提示词

![来源效果图：羊皮纸说明中穿插紫色混沌、绿色持续、青色召唤物图标与下划线关键词](assets/inline-affix-icons/reference.png)

图中普通正文维持统一字体与底色；只有“混沌、持续、召唤物”使用各自图标、文字颜色和下划线。图标跟随文本排版，不是悬在文字上方的独立按钮。底部分割线和价格栏是面板内容，不属于词缀标识本身。

```text
请将本项目说明文案中的机制词做成“内联图标 + 语义色文字”的效果，参考所附截图。
先核对项目引擎、字体、文本容器、目标宽度和实际语义标签。
正文继续使用纯文本配置，不在 TSV / JSON 正文中写死 BBCode。
建立关键词到图标、颜色的注册表，同一机制在各面板保持相同含义。
按本条目提供的 tags 匹配；长词优先，不反复处理已经生成的富文本。
原始正文按纯文本转义，图标缺失时保留可读的高亮关键词。
图标约为字号的 1.15～1.20 倍，靠资源透明留白控制邻接间距。
确认宽度与排版完成后调整说明高度，让分割线、价格栏和背景同步下移。
检查最长词、最长文案、窄屏、多行、缺资源、浅深底色和导出包。
不要把整张参考面板当作新 UI 文案，也不要从示意图推定所有图标均已交付。
```

## 2. 数据与渲染分离

配置数据保存自然语言和独立的语义标签，例如：

```json
{
  "detail": "从毒虫腹中剖出来的毒囊，能加工出混沌、持续、召唤物词缀。",
  "tags": ["混沌", "持续", "召唤物"]
}
```

渲染层把相关关键词转换为图标和着色文字。这样同一个概念可以在背包、提示框、技能栏共用一套资源，翻译或改文案时也不用同时维护富文本标签。

生产接入优先传本条目的 `tags`，避免把普通句子中的“持续”等通用词也当作机制。标签表只能缩小匹配范围，仍不能理解同一句话中该词的不同含义；需要精确区分时由数据层提供语义片段，不继续堆叠字符串替换规则。

## 3. 图标制作与小尺寸可读性

| 项目 | 来源建议与执行边界 |
|---|---|
| 源画布 | 64×64 px，透明 RGBA PNG；只是此方案的制作基准，不保证任意高分辨率缩放都不模糊 |
| 正文显示尺寸 | 字号的约 1.15～1.20 倍；22 px 正文可先试 26×26，18 px 可先试 21×21 |
| 主体占比 | 约为画布边长的 75%～80%，以最外层轮廓计算；64 px 下主体约 48～51 px，居中后每侧约 6～8 px 留白 |
| 外描边 | 64 px 下约 2.5～3 px 的深色圆润轮廓，参考 `#160D08`；画完后再核对最终留白 |
| 必看尺寸 | 以 24×24、26×26 在真实底板上检查，不能只看 64 px 原图 |
| 间距 | `[/img]` 后直接连接彩色关键词，优先靠透明留白形成视觉间距；必要时按实际字体调整 |

原稿同时给出“主体 75%～80%”与“四周 4～6 px”，两组数字不完全一致。本篇以最终占比作为统一基准，避免描边后实际又挤满画布。

物理、近战、攻击等特定武器概念可使用剑、斧、双刃；暴击、穿透、范围、速度等跨攻法概念优先采用爆裂星芒、破盾射线、扩散箭头、翅膀等符号，避免让玩家误以为只能用于某种武器。

示例路径如下，语义键使用小写英文，保留来源资源前缀的大小写：

```text
res://assets/image/ICON/TAG/
├── ICON_TAG_chaos.png
├── ICON_TAG_dot.png
├── ICON_TAG_minion.png
└── ICON_TAG_crit.png
```

导出平台可能区分路径大小写，应逐字匹配文件名。缺图时的文字降级方便保全说明，不应掩盖资源漏交或漏导出。

## 4. 配色：语义相同，浅深底板分别选色

不要直接取图标最亮像素给文字。亮黄、浅青和亮白落在浅底板上容易失去辨识度；浅色底一般需要同色相中更深的文字，深色底一般需要更亮的文字。

下表完整保留来源提供的 27 种浅底参考色，以羊皮纸色 `#F3E9D2` 为例。它不是所有字体、字号和背景上均可直接通过可读性验收的色表；深底 `#1E1814` 应另配主题颜色，而非原样复用。

| 关键词 | 语义键 | 浅底文字参考色 |
|---|---|---|
| 暴击 | `crit` | `#d94b16` |
| 穿透 | `pierce` | `#c27410` |
| 火焰 | `fire` | `#d6331c` |
| 攻击 | `attack` | `#4a6580` |
| 物理 | `physical` | `#4b5866` |
| 近战 | `melee` | `#9c661a` |
| 冰冷 | `cold` | `#1d7ec2` |
| 范围 | `area` | `#d46614` |
| 闪电 | `lightning` | `#bd8408` |
| 速度 | `speed` | `#1b8ab0` |
| 投射物 | `projectile` | `#3d8c32` |
| 法术 | `spell` | `#8e32c4` |
| 魔力 | `mana` | `#1e60cc` |
| 智慧 | `intelligence` | `#324cb5` |
| 混沌 | `chaos` | `#6b21a8` |
| 持续 | `dot` | `#2d9628` |
| 召唤物 | `minion` | `#1b8a8f` |
| 力量 | `strength` | `#c4252b` |
| 生命 | `life` | `#d4243b` |
| 护甲 | `armor` | `#506478` |
| 敏捷 | `agility` | `#208f3f` |
| 闪避 | `evasion` | `#1c82ba` |
| 命中 | `accuracy` | `#cc2e2e` |
| 护盾 | `shield` | `#1b78c4` |
| 格挡 | `block` | `#a87418` |
| 元素 | `elemental` | `#217ea8` |
| 抗性 | `resist` | `#228566` |

图标形状、文字和可选下划线共同传达含义，不只靠颜色区分。原稿的明度区间是选色经验，不等于文字与背景的对比度已经合格。

## 5. Godot RichTextLabel 接入

### 5.1 节点配置

本篇示例按 Godot 4.4 接口核对；其他 4.x 版本仍应读取对应文档。

```gdscript
desc_label.bbcode_enabled = true
desc_label.scroll_active = false
desc_label.threaded = false
desc_label.fit_content = false
desc_label.autowrap_mode = TextServer.AUTOWRAP_WORD_SMART
desc_label.add_theme_constant_override("line_separation", 8)
```

这里采用手动测高，所以关闭 `fit_content` 和线程排版。字号、粗细和默认正文颜色沿用项目主题。`line_separation = 8` 是起点，字体、图标与缩放改变后重新看实际行距。

### 5.2 内联格式与对齐

```bbcode
[img width=26 height=26 align=center]res://assets/image/ICON/TAG/ICON_TAG_chaos.png[/img][color=#6b21a8][u]混沌[/u][/color]
```

Godot 4.4 图片参数使用 `align=center`；本篇不沿用来源示例的 `valign=center`。官方 4.4 解析器读取的是 `align`，默认值也是中心对齐，因此未知参数可能看上去“也能对齐”，却没有真正生效。

中心对齐是排版指标的中心，不保证任意字体和图标内容都视觉上完全居中；仍需调整透明留白或字体。`[u]` 可按风格去掉，也可在主题中选择粗体。普通关键词加下划线不会自动成为可点击链接。

`img` 和后面的文字是两个内联元素，这个写法不保证二者在极窄行尾永不分开。先检查真实最小宽度；若产品要求整块不可拆分，应使用能作为一个排版单元参与换行的自定义实现，不能仅靠加空格承诺解决。

## 6. 完整格式化示例

来源采用“长词优先 + 私有区占位符”的两段替换，目的是避免后续关键词污染已生成的标签和路径。本篇改为从左到右扫描原文，每个位置优先匹配最长关键词；生成内容不再参与后续匹配，也不占用正文私有区字符。

输入契约是纯文本；即使正文里出现 `[color]` 等字符串，也应作为普通文字显示。不要把本函数的输出再次作为输入，或传入已排版的 BBCode 文档。

```gdscript
class_name InlineTagFormatter
extends RefCounted

const ICON_ROOT := "res://assets/image/ICON/TAG/"
const TAGS := {
	"暴击": {"key": "crit", "color": "#d94b16"},
	"穿透": {"key": "pierce", "color": "#c27410"},
	"火焰": {"key": "fire", "color": "#d6331c"},
	"攻击": {"key": "attack", "color": "#4a6580"},
	"物理": {"key": "physical", "color": "#4b5866"},
	"近战": {"key": "melee", "color": "#9c661a"},
	"冰冷": {"key": "cold", "color": "#1d7ec2"},
	"范围": {"key": "area", "color": "#d46614"},
	"闪电": {"key": "lightning", "color": "#bd8408"},
	"速度": {"key": "speed", "color": "#1b8ab0"},
	"投射物": {"key": "projectile", "color": "#3d8c32"},
	"法术": {"key": "spell", "color": "#8e32c4"},
	"魔力": {"key": "mana", "color": "#1e60cc"},
	"智慧": {"key": "intelligence", "color": "#324cb5"},
	"混沌": {"key": "chaos", "color": "#6b21a8"},
	"持续": {"key": "dot", "color": "#2d9628"},
	"召唤物": {"key": "minion", "color": "#1b8a8f"},
	"力量": {"key": "strength", "color": "#c4252b"},
	"生命": {"key": "life", "color": "#d4243b"},
	"护甲": {"key": "armor", "color": "#506478"},
	"敏捷": {"key": "agility", "color": "#208f3f"},
	"闪避": {"key": "evasion", "color": "#1c82ba"},
	"命中": {"key": "accuracy", "color": "#cc2e2e"},
	"护盾": {"key": "shield", "color": "#1b78c4"},
	"格挡": {"key": "block", "color": "#a87418"},
	"元素": {"key": "elemental", "color": "#217ea8"},
	"抗性": {"key": "resist", "color": "#228566"},
}


static func format_text(
	detail: String,
	target_tags: Array = [],
	icon_size: int = 26,
	underline: bool = true
) -> String:
	# 先消除 CRLF，不能把其中的 CR 单独替换成额外换行。
	var body := detail.replace("\r\n", "\n").replace("\r", "\n")
	var marks := _collect_marks(target_tags)
	var output := PackedStringArray()
	var cursor := 0
	var plain_start := 0
	var display_size := maxi(1, icon_size)
	while cursor < body.length():
		var matched := ""
		for mark in marks:
			if body.substr(cursor, mark.length()) == mark:
				matched = mark
				break
		if matched.is_empty():
			cursor += 1
			continue
		output.append(_escape_plain(body.substr(plain_start, cursor - plain_start)))
		output.append(_build_tag(matched, display_size, underline))
		cursor += matched.length()
		plain_start = cursor
	output.append(_escape_plain(body.substr(plain_start)))
	return "".join(output)


static func _collect_marks(target_tags: Array) -> Array[String]:
	var marks: Array[String] = []
	var source: Array = TAGS.keys() if target_tags.is_empty() else target_tags
	for item in source:
		var mark := str(item).strip_edges()
		if TAGS.has(mark) and mark not in marks:
			marks.append(mark)
	marks.sort_custom(func(a: String, b: String) -> bool:
		if a.length() == b.length():
			return a < b
		return a.length() > b.length()
	)
	return marks


static func _escape_plain(value: String) -> String:
	# 只转义左方括号，避免第二轮替换再破坏刚生成的 [lb]。
	return value.replace("[", "[lb]")


static func _build_tag(mark: String, icon_size: int, underline: bool) -> String:
	var meta: Dictionary = TAGS[mark]
	var label := _escape_plain(mark)
	if underline:
		label = "[u]%s[/u]" % label
	var text_part := "[color=%s]%s[/color]" % [str(meta["color"]), label]
	var icon_path := ICON_ROOT + "ICON_TAG_" + str(meta["key"]) + ".png"
	if not ResourceLoader.exists(icon_path):
		return text_part
	return "[img width=%d height=%d align=center]%s[/img]%s" % [
		icon_size, icon_size, icon_path, text_part
	]
```

调用示例：

```gdscript
desc_label.text = InlineTagFormatter.format_text(
	"从毒虫腹中剖出来的毒囊，能加工出混沌、持续、召唤物词缀。",
	["混沌", "持续", "召唤物"],
	26,
	true
)
```

这份 API 中空 `target_tags` 表示扫描所有已注册词；未知标签和未注册词保留为普通正文。若需要“本条目没有标签，完全不高亮”，应在调用层明确按纯文本显示，而不是把空列表误当成此含义。

需要“攻击速度”等复合词时，先为它注册独立语义，再与“攻击”“速度”共同参与长度排序。词库扩大或引入英文后，应按真实需求补分词或边界规则；当前示例只面向小规模中文机制词，不能当作自然语言解析器。

## 7. 高度自适应与面板尾部

先确定正文的有效宽度，再赋值和测高。对于普通 `Control` 下手动定位的子节点，可以在文本更新后延迟一轮布局，再计算正文底部：

```gdscript
func update_description(detail: String, tags: Array) -> void:
	desc_label.text = InlineTagFormatter.format_text(detail, tags)
	call_deferred("_fit_card_tail")


func _fit_card_tail() -> void:
	# 以下间距变量从本项目的初始布局取得，不是跨项目固定数值。
	var desc_h := maxf(_desc_min_h, float(desc_label.get_content_height()))
	var desc_bottom := desc_label.offset_top + desc_h
	desc_label.offset_bottom = desc_bottom
	divider_bottom.offset_top = desc_bottom + _divider_gap
	divider_bottom.offset_bottom = divider_bottom.offset_top + _divider_h
	price_row.offset_top = desc_bottom + _price_gap
	price_row.offset_bottom = price_row.offset_top + _price_h
	card_root.offset_bottom = price_row.offset_bottom + _bottom_pad
```

该片段要求相关节点处于同一坐标体系、适用固定顶部锚点，并由项目定义这些节点与间距变量。它是布局接入片段，不是独立场景脚本。

若父级是 `Container`，优先让容器管理高度和位置，配置好可用宽度后使用 `fit_content`；不要同时用手工偏移与容器争夺布局。若启用 `threaded`，应等待 `finished` 后测量，不能继续假定赋值后所有行都已排版。

横向宽度、语言、字体或 UI 缩放变化后重新测高；背景应包住价格栏的底边，不能仅根据正文高度截断。窄宽度下也要核对图标、关键词、标点与行尾孤字。

## 8. 实战避坑与资源交付

| 问题 | 处理方式 |
|---|---|
| 图标与中文字之间出现大缝 | 来源曾在窄空格 U+2009 上遇到回退或过宽；这与字体有关，不推广为所有中文字体都缺字。先去掉额外空格，检查资源留白 |
| 长短词或生成的路径被二次替换 | 长词优先，只扫描原始纯文本；不对生成的 BBCode 再循环 `replace()` |
| CRLF 变成两个换行 | 先把 `\r\n` 归一化为 `\n`，再处理剩余 `\r` |
| 方括号被当成标签 | 原始片段先转义，避免正文或配置字段意外成为 BBCode |
| Variant 推导失败 | 先 `str(item)` 再 `strip_edges()`，对字典数据和中间变量按需写明类型 |
| 图标缺失仍能看到文字 | 属于运行时降级，不表示资源交付通过；另查缺图、大小写、导入与导出清单 |
| 图标将说明挤成第三行 | 按真实字号与词条组合检查最窄面板，调整文案、图标尺寸或布局；“多占几个汉字”仅是估算 |
| 路径在编辑器可用、导出后失败 | 重新导入外部新增 PNG，再检查导出包含范围和实际包内路径 |

使用已安装的 Godot 控制台程序导入目标项目，例如：

```powershell
& 'D:\Tools\Godot\Godot_console.exe' --headless --path 'D:\Projects\YourGame' --import --quit
```

以上路径是占位示例，不是本机已发现的安装位置。本次蒸馏没有执行它，也没有导入或修改源游戏。

## 9. 可选图标制作流程

来源还给出一条可批量保持风格的制作路线，不要求所有项目必须采用：

1. 在 64×64 SVG 画布内设计简洁轮廓和有限的渐变层次，控制主体范围。
2. 用目标 Godot 版本的 `Image.load_svg_from_string(svg_text, 4.0)` 以 4 倍比例栅格化，再输出透明图。
3. 使用 Pillow 等工具归一化主体比例，根据 Alpha 轮廓制作深色描边，最后以 LANCZOS 缩回 64×64。
4. 同时输出 64×64 原尺寸和 26×26 内联尺寸的一览图，分别放在目标浅底与深底上检查。

描边会扩大轮廓，处理后再次测主体占比与透明边距，不能机械把归一化、描边叠加后仍当作原占比。本次未生成或上传新的 27 张图标；随文图片是用户提供的效果参照。

## 10. 交付检查与来源

以下是目标项目接入时的检查项，不表示本次已执行游戏验收：

- [ ] 同一概念在各面板的图标、语义键和主题色一致，正文配置没有混入 BBCode。
- [ ] 当前词条的标签范围正确，复合词、重复词和未知标签行为明确。
- [ ] 方括号作为正文显示，CRLF 不产生额外空行，已生成的路径不被再次匹配。
- [ ] 图标在 24 / 26 px 下轮廓清楚，浅深底文字可读，形状与文字能辅助辨识颜色。
- [ ] 最小宽度、最长标签、三词组合、多行说明和字体缩放不遮挡底部分割线或价格。
- [ ] 明确验证图片与文字的换行效果；没有把它们误当成不可拆分组件。
- [ ] 缺图和未导入资源可以被开发检查发现；导出包真实加载正常。

本次文档核对以用户原稿和截图为来源，示例代码有整理修改；不继承原稿“通用、可直接复用、已验证”等表述作为跨项目运行结论。

来源列出的项目参考为《传奇铁匠铺》的 `scripts/item_info_panel.gd`、`scripts/side_bar.gd`、`scripts/play_screen.gd`、`docs/配置表/1.材料.tsv` 及 `assets/image/ICON/TAG/ICON_TAG_*.png`。本次未读取这些文件，不向公开文档复制用户电脑上的绝对路径。

官方核对入口：

- [Godot 4.4：BBCode 与图片参数](https://docs.godotengine.org/en/4.4/tutorials/ui/bbcode_in_richtextlabel.html)。
- [Godot 4.4：RichTextLabel](https://docs.godotengine.org/en/4.4/classes/class_richtextlabel.html)。
- [Godot 4.4 解析器源码](https://github.com/godotengine/godot/blob/4.4-stable/scene/gui/rich_text_label.cpp#L4985)，`img` 的 `align` 参数读取见同文件约 5060 行。

*素材来源：《词缀内联图标规范.md》及用户提供的 447×190 效果截图，2026-12-03。原稿 SHA-256：`823ad354be3de6675074d6241101ebddbdc33f48e8e92c3acb5661cc3a0af9ba`。*

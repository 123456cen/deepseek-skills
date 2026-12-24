# DeepSeek Harness Skills · 动画十二法则 & Blender Cycles 预检

两个为 DeepSeek Harness（DSH）编写的可复用 skill：一个把“动起来好看”拆成可执行的动作设计与 AI 视频提示词；一个把 Blender / Cycles 从“能出片”变成“先验证、再确认、后可回退”的正式渲染流程。

全部是中文 Markdown，无外部依赖。文件按需读取，适合直接安装或二次修改。

## 仓库里有两个 skill

| Skill | 一句话功能 | 典型使用场景 |
|---|---|---|
| [`animation-12-principles`](animation-12-principles/SKILL.md) | 动画十二法则底座的**动作导演 & AI 视频提示词工程师**：把一句话画面变成动作链、时间轴、可直接复制的提示词和分级验收。 | AI 视频、角色动画、分镜、书籍口播 B-roll、MV、调酒/产品慢动作；动作僵硬、没有重量、生成翻车要修。 |
| [`blender-cycles-preflight`](blender-cycles-preflight/SKILL.md) | Blender / Cycles 的**渲染预检与确认闸门**：建模时轻量，正式出图/出片前才完整审计、实测 A/B、配通道与可回退合成，等你确认再渲。 | 准备在 Blender 出最终静帧或动画；想先知道怎么降噪、采样、管色彩和通道，避免盲目渲染烧时间。 |

---

## 1. animation-12-principles · 动画十二法则

### 它做什么

它不是列十二条法则的百科，而是把叙事、动作、镜头、声音和风格收束成一份生成前能用的动作导演方案。

输入一句动作设想或一段翻车描述，它输出：

- **一句话方案**：这一镜给观众看什么、起什么情绪、最后留什么。
- **动作链**：从预备 → 启动 → 主动作 → 接触/高潮 → 缓冲 → 收势，标重心、接触点、惯性残留。
- **时间轴**：4–6 行；含画面、动作、镜头、声音、所用法则。默认 24fps，短视频 30fps。
- **可直接复制的提示词**：给模型的是连贯自然语言，不写逐秒时间码，不把方案表格塞进提示词。
- **验收**：≤5 条负面约束 + 3 条 P0 验收；生成后先排致命问题再谈质感。

默认只给这五块，默认**单镜、一条提示词**；用户明确要求多镜头或完整方案时才展开。修复任务只给“结论 + 修复步骤 + 新提示词 + 负面约束 + P0 验收”。

### 核心设计

- **冲突时按此排序**：叙事清楚 → 静音可读 → 物理可信 → 风格夸张 → 细节密度。
- **写实红线**：真人 / 写实风格中，挤压拉伸只给布料、液体、头发、软道具；人物本体靠预备—缓冲—惯性表现重量，不压扁拉长。
- **配额**：法则最多用 6 条，增强层 ≤2，细节反馈 ≤2；一镜最多两个镜头运动。不堆砌术语。
- **分档输出**：只要提示词、常规方案、完整方案、修复，各有固定输出契约。
- **风格动作语法**：写实、电影感、动漫、水墨、定格、CG 等不同风格对应不同动作与物理尺度。
- **不编事实**：书名、作者、历史、配方、品牌参数只用用户提供或可核实的信息，缺就标“待确认”。

### 文件导航

| 文件 | 什么时候读 |
|---|---|
| [`SKILL.md`](animation-12-principles/SKILL.md) | 入口：路由、铁律、执行流程、默认输出契约。 |
| [`references/principles.md`](animation-12-principles/references/principles.md) | 十二法则与动作物理本体。 |
| [`references/enhancement.md`](animation-12-principles/references/enhancement.md) | 表演层次、镜头语言、视觉风格、细节反馈。 |
| [`references/prompts.md`](animation-12-principles/references/prompts.md) | 写连贯提示词、负面约束与模型适配。 |
| [`references/repair.md`](animation-12-principles/references/repair.md) | 生成翻车/动作僵硬的诊断与最小修复路径。 |
| [`templates/ai-shot.md`](animation-12-principles/templates/ai-shot.md) | 常规 AI 镜头的默认骨架。 |
| [`templates/book-oral.md`](animation-12-principles/templates/book-oral.md) | 读书口播 / 文学类竖屏 B-roll：低饱和、旧照片感、克制的手部与旧书细节。 |
| [`templates/cocktail.md`](animation-12-principles/templates/cocktail.md) | 调酒 / 饮品 / 产品慢动作的物理与质感模板。 |

### 边界

- 用于**动作设计和提示词内容**。具体模型（MiniMax H3、Seedance、Kling 等）的格式以对应提示词 skill 为准。
- 不处理网页交互、CSS/GSAP 动效、纯静态出图、纯文案、翻译。
- 不承诺一条提示词就出片；长镜头、多角色、精细手部、画面文字要拆镜、补关键帧或多次生成。

### 直接这样说

```text
用 animation-12-principles 设计一个 6 秒竖屏镜头：雨后夜巷，一位穿风衣的女人走过积水。
```

```text
这段生成的走姿像飘着、没有重量，按 animation-12-principles 修：先别重写整份方案，只给修复步骤和新提示词。
```

```text
用 animation-12-principles 给《活着》里的一句摘录做 6 秒竖屏 B-roll，只要手和旧书，不要露脸。
```

---

## 2. blender-cycles-preflight · Blender Cycles 正式渲染预检

### 它做什么

让 Blender / Cycles 出图分成两种节奏，不再每次改材质都跑一整套重流程：

| 档位 | 何时 | 做什么 |
|---|---|---|
| **轻量档** | 建模、试形、改材质、快速预览、问参数 | 只做当前动作，小预算预览；不跑完整 A/B、多通道 EXR 或长报告；不启动正式渲染。 |
| **正式档** | 正式/最终渲染，或明确要求预检 | 留证审计 → 色彩管理 → 效率 A/B → 动画/静帧质检 → 通道、EXR/PNG 与可回退合成 → 交报告并停下等你确认。 |

### 核心设计

- **确认闸门**：报告未出、用户未明确确认前，不启动全帧序列或最终静帧；是否渲染由用户最终决定。
- **非破坏**：不覆盖原 `.blend`；能改观感的操作先作为待确认候选，默认不动相机、构图、模型、灯光、材质外观和动画。
- **实测 A/B**：同帧、同机位、同最终分辨率、同随机种子；一次只改一组，先完整全帧对比，不能拿局部 Region 耗时按面积推算整段动画。
- **色彩管理不凭名称下结论**：AgX 只是候选；同时看线性数据和显示结果。EXR 场景线性，PNG 走显示变换且 16-bit；默认给原图直出，合成版另出可回退。
- **按需开通道**：只开后期真的会用的 pass；Light Groups、Cryptomatte、AOV 以及元数据、色彩标签都要写清。
- **合成默认中性**：总开关默认关闭，曝光、调色、辉光、镜头效果可分别启用/关闭；关闭应与 Beauty 直通一致。
- **成本说人话**：写清单帧耗时、帧数、总耗时和存储，估算与实测分开，没测不编数字。

### 文件导航

| 文件 | 什么时候读 |
|---|---|
| [`SKILL.md`](blender-cycles-preflight/SKILL.md) | 入口：两档判断、铁律、正式流程、输出与止损。 |
| [`references/audit-and-color.md`](blender-cycles-preflight/references/audit-and-color.md) | 留证审计、色彩管理、两张 16-bit PNG 和 A/B 验收。 |
| [`references/efficiency.md`](blender-cycles-preflight/references/efficiency.md) | 自适应采样、光程、降噪、Light Tree、Persistent Data 等候选；耗时与存储估算。 |
| [`references/passes-compositor.md`](blender-cycles-preflight/references/passes-compositor.md) | Pass 选型、Light Groups/Cryptomatte/AOV、EXR/PNG、可回退合成。 |
| [`templates/preflight-report.md`](blender-cycles-preflight/templates/preflight-report.md) | 可直接填写的正式预检报告模板。 |

### 边界

- 这是一个**渲染前检查与成本控制 skill**，不是建模、灯光或材质的美术指导，也不替代 Blender 本体。
- 只读干跑验证过路由和护栏；真实 Blender A/B 耗时必须以你机器上的实测为准。
- 如果改动可能影响画面观感，先问，不默默改构图/灯光/材质。

### 直接这样说

```text
这个场景要正式出最终动画。先按 blender-cycles-preflight 做完整预检，给我优化前后试渲、参数、耗时和存储；我确认前别开始最终渲染。
```

```text
先把圣诞树顶部粒子调细一点，只做轻量预览，不用完整预检。
```

```text
我后期只做整体调色和轻微辉光，帮我定要哪些 pass、EXR 和 PNG 怎么出，别改灯光材质。
```

---

## 安装

DSH 从用户目录下的 `.dsh/skills/` 发现 skill。把各自文件夹复制进去即可，**文件夹名保持与 SKILL.md 的 name 一致**。

Windows PowerShell（在仓库根目录）：

```powershell
New-Item -ItemType Directory -Force "$HOME\.dsh\skills" | Out-Null
Copy-Item -Recurse -Force ".\animation-12-principles" "$HOME\.dsh\skills\"
Copy-Item -Recurse -Force ".\blender-cycles-preflight" "$HOME\.dsh\skills\"
```

macOS / Linux：

```bash
mkdir -p ~/.dsh/skills
cp -R animation-12-principles blender-cycles-preflight ~/.dsh/skills/
```

安装后在 DSH 的可用技能目录刷新确认即可。也可以不安装，直接把对应的 Markdown 当提示词资料阅读。

## 仓库结构

```text
deepseek-skills/
├── README.md
├── animation-12-principles/
│   ├── SKILL.md
│   ├── references/
│   │   ├── principles.md
│   │   ├── enhancement.md
│   │   ├── prompts.md
│   │   └── repair.md
│   └── templates/
│       ├── ai-shot.md
│       ├── book-oral.md
│       └── cocktail.md
└── blender-cycles-preflight/
    ├── SKILL.md
    ├── references/
    │   ├── audit-and-color.md
    │   ├── efficiency.md
    │   └── passes-compositor.md
    └── templates/
        └── preflight-report.md
```

## 两个 skill 怎么配合

1. **生成前**：用 `animation-12-principles` 确定动作、镜头、提示词和验收点，减少“动起来不像真的”的翻车。
2. **Blender 出图时**：建模/试形先轻量预览；要正式出图或出片时再用 `blender-cycles-preflight` 审计、A/B、估算并停下等你确认。
3. 技能按任务分别加载，不存在强依赖，可以单独安装。

## 说明

- 内容以仓库内 `SKILL.md` 为入口；改版时只需编辑对应文件夹，DSH 重新加载即可。
- 本仓库是这两套 skill 的公开分发版；不包含生成出的图片、视频、网页工程或第三方软件。
- 如发现某条参数在你的 Blender 版本、显卡或素材上不适用，以实测结果为准，并把复测记录补进预检报告。

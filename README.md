# DeepSeek Skills · 把想法做成成品的中文技能与 Agent 包

四个给 DeepSeek Harness（DSH）用的中文 skill（也适用于任何支持 `SKILL.md` 的 Agent 工具），外加一个独立的 DSH Agent 预设 **[小练 Xiaolian · 学习陪练](learning-companion-agent/README.md)**。四个 skill 按任务独立加载、不互相依赖；学习陪练有自己的工作方法、工具与长期学习空间。

> 2026-12-26 更新：新增 **小练 Xiaolian · 学习陪练 Agent**——不是课程表生成器，而是陪你守住一条主线、真做出结果并验收的长期学习 Agent。
> 2026-12-25 更新：新增 **艺术风格导演** 与 **需求编译器**；原有 **动画十二法则**、**Blender Cycles 预检** 保留。

## 30 秒选对

| 我现在想…… | 用哪个 | 它给我什么 |
|---|---|---|
| 让视频里的动作更真实、更有重量，或修一张“飘着”的镜头 | [`animation-12-principles`](animation-12-principles/SKILL.md) | 动作链、时间轴、可直接复制的提示词、负面约束、P0 验收 |
| 用 Blender / Cycles 正式出图或出片，但怕盲目渲染烧时间 | [`blender-cycles-preflight`](blender-cycles-preflight/SKILL.md) | 两档流程、优化前后 A/B、通道与可回退合成、耗时/存储估算；你确认才渲 |
| 有画面、产品、文案或照片的想法，但不知道叫什么风格 | [`art-style-director`](art-style-director/SKILL.md) | 主推风格 + 备选 + 可直接用的英文生图提示词 + 参考图与验收 |
| 话没说完、满嘴口语，怕 AI 理解偏、反复追问 | [`intent-compiler`](intent-compiler/SKILL.md) | 内部先理清真实目的与硬约束；能直接办就直接办，最多问 1–2 个关键问题 |
| 想长期学会一件事：有人陪你定一条主线、真的做出来、按证据复盘，而不是再收一份课表 | [`learning-companion-agent`](learning-companion-agent/README.md) | 独立 DSH Agent 预设：一条主线、X/Y/Z 地图、真实验收、本地学习空间、可查证的行业备课 |

**四个 skill 都是独立文件夹，可以只装一个；学习陪练是 Agent 预设，安装方式不同，见下文。**

![style](https://img.shields.io/badge/skills-4%20%2B%20agent-1-2563eb) ![语言](https://img.shields.io/badge/中文-SKILL.md-0f766e) ![格式](https://img.shields.io/badge/格式-Markdown%20%2B%20参考图-475569)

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

## 3. art-style-director · 艺术风格导演

### 它做什么

把一句“我想要这种感觉”变成选得对、说得清、能直接出图的风格方案。它不是 115 种流派的百科全书，而是一个先能用起来的**风格选型主库**：

- **25 张风格卡**：每张有 5–7 条可观察的视觉指纹、2 个易混风格边界、英文生图提示词核心和验收点。
- **50 张开放许可参考图**：每张卡 2 张，全部重新选自 The Met、Cleveland Museum of Art 的 CC0 馆藏（36 张）与 Pexels（14 张）；逐张来源和许可见 `references/sources.md`。
- **五类视觉方向**：绘画经典、现代绘画、非西方与早期图像传统、设计与建筑、当代视觉。

默认输出：**主推风格 → 备选 → 可直接用的英文提示词 → 负面约束 → 2–3 个验收点**。如果用户指定的风格与用途冲突，会先说明，再给更匹配的替代。

### 25 个风格

- **绘画经典**：巴洛克、洛可可、浪漫主义、现实主义、印象派、后印象派
- **现代绘画**：表现主义、立体主义
- **非西方与早期图像传统**：浮世绘、拜占庭、中国山水、印度细密画、伊斯兰几何纹样、古埃及墓室壁画、古希腊红绘陶器
- **设计与建筑**：新艺术运动、装饰艺术、包豪斯、哥特建筑、粗野主义建筑、参数化建筑
- **当代视觉**：赛博朋克、蒸汽波、Y2K、蒸汽朋克

### 核心设计

- 先读 `style-index.md`，只打开主推和备选两张卡，**不把 25 张卡一次性塞给模型**。
- 风格不绑定画家：画家和名作只作例子；v0.1 不单列画家卡或技法卡。
- 只借视觉语言：不照搬参考图的构图、角色、签名、商标；不在世艺术家/品牌/受保护角色的直接模仿，会改写成可观察的视觉特征。
- 不是艺术史数据库：不用于作者考证、真伪鉴定或投资判断。
- 来源透明：所有图的馆藏编号、作品名、作者/机构和许可都列在卡片与来源表中。

### 文件导航

| 文件 | 什么时候读 |
|---|---|
| [`SKILL.md`](art-style-director/SKILL.md) | 入口：来意判断、读取规则、输出契约。 |
| [`README.md`](art-style-director/README.md) | 使用说明、25 个风格清单、来源与边界。 |
| [`references/style-index.md`](art-style-director/references/style-index.md) | 先读这个：25 个风格速查 + 路由。 |
| [`references/style-cards/`](art-style-director/references/style-cards) | 确定主推/备选后，只读对应卡片。 |
| [`references/prompt-playbook.md`](art-style-director/references/prompt-playbook.md) | 混搭、改图、提示词和验收时才读。 |
| [`references/sources.md`](art-style-director/references/sources.md) | 50 张参考图的来源、馆藏链接与许可。 |
| [`references/QA.md`](art-style-director/references/QA.md) | v0.1 验收记录、3 个盲测和已知限制。 |

### 直接这样说

```text
用 art-style-director：我在做读书口播，讲《月亮与六便士》，想要一张竖屏封面——一个穿深色外套的中年男人，雨后的巴黎街头，抬头看月亮，孤独、体面，不要太花。
```

```text
我想做一款高端婴儿润肤霜，但想要干净、清甜、通透的感觉。原本有人让我用巴洛克，你觉得合适吗？给我一个更合适的方向和提示词。
```

---

## 4. intent-compiler · 需求编译器

### 它做什么

在动手前，把日常口语快速编译成一个能执行的任务：**要办成什么、什么不能搞错、缺什么、怎样算完成**。目标不是让用户走一套流程，而是少误解、少返工、少打扰。

- 明确的请求：内部快速预检，**直接回答或办理**，不展示分析。
- 常见小缺口：先给合理默认的可用版本，说明关键假设，不把选择题丢回给用户。
- 真有歧义：最多问 1–2 个如果答错就会白做的问题，给选项和推荐。
- 花钱、删除、发布、对外承诺、隐私、医疗/法律/投资等高风险操作：先说明并等确认。
- 20 个需求方法只是工具箱：每次最多用 2–3 个，默认不向用户报术语；只有复杂任务才读 `references/toolbox.md`。

### 怎么触发

1. **手动点名（安装后立即可用）**：

   ```text
   用需求编译器：……
   ```

   还可以说“先帮我理清需求，别急着做”“只帮我优化提示词，不执行”“先跟我讨论，不要动手”“你理解偏了，我真正要的是……”。

2. **每条请求自动预检（需要一条 AGENTS.md 规则）**：DSH 的 skill 本身不会监听消息。把 [`intent-compiler/README.md`](intent-compiler/README.md) 里“DSH 自动触发”那段规则复制到你的工作区 `AGENTS.md`。之后：
   - 简单明确的请求：内部过一遍，直接办，不读取全文；
   - 含糊、矛盾、多步骤、返工代价大：自动按需加载 `intent-compiler`；
   - 纯寒暄：正常回应，不套流程。

   换工作区或换客户端时，重新加那几行即可。

### 文件导航

| 文件 | 什么时候读 |
|---|---|
| [`SKILL.md`](intent-compiler/SKILL.md) | 入口：内部预检、推进档位、六条铁律、输出模式。 |
| [`README.md`](intent-compiler/README.md) | 触发方式、行为对照、例子、自动触发规则、安装。 |
| [`references/toolbox.md`](intent-compiler/references/toolbox.md) | 20 个方法及对应场景；需要选方法时读，不逐条扫。 |
| [`QA.md`](intent-compiler/QA.md) | 静态检查与 4 条盲测记录。 |

### 直接这样说

```text
用需求编译器：我明天请朋友来家里喝酒，想买点酒，预算 100 以内，不要太甜的，你帮我选。
```

```text
用需求编译器，只帮我改提示词，不执行：帮我写个卖酒的文案。
```

---

## 5. 小练 Xiaolian · learning-companion-agent · 学习陪练（Agent 预设）

> **认名字**：这个 Agent 叫 **小练**（英文署名 **Xiaolian**）。仓库目录是 `learning-companion-agent`；在 DSH 的预设列表里显示为「**小练 · 学习陪练**」。

### 它是什么

不是一段角色提示词，也不是普通 skill。它是一个已经装好自己工作方式、工具组和长期记忆目录的 **DSH Agent 预设**：你换一个会话，它仍能接着上次的地图、尝试和证据往下走。

它只盯三件事：**你要去哪、现在卡在哪、下一步怎样才做得动。** 第一次来就先接住你的真实情况，不丢大而全的课表；守住一条主线，把目标写清成可验收的小 X 和必须跨的 Z，先试一个今天做得动的小步。到点按事先标准说「到了 / 没到 / 证据不够」，而不是只夸你努力。经你同意，才在工作区 `.learning-space/<方向名>/` 写画像、地图、证据和复盘；可看、可改、可删。没有后台定时，也不会自动全天学习。

公开版只带六份空白模板和通用方法库，不含作者或任何人的学习档案；新用户的学习空间从零开始，只会在对话里问清、经你同意后，按你确认的内容逐步填写。

### 直接这样说

```text
我想把 ____ 学到能 ____，但总卡在 ____。别先给我大计划，先帮我定一条主线，带我走一小步。
```

### 安装（和 skill 不一样）

学习陪练是 **本地插件 bundle**，不要把它复制到 `.dsh/skills/`。最短路径：

1. 克隆或下载本仓库，保留 `learning-companion-agent/bundle/` 目录完整；
2. 在仓库根目录运行 `node learning-companion-agent/bundle/build-preset.mjs`（需要 Node.js 18+；这一步会把方法库和模板的本机路径写进生成的预设文件）；
3. 打开 DSH → **Plugins / 插件** → **Add plugin / 添加插件** → 选中 `learning-companion-agent/bundle` 文件夹，确认「学习陪练」已启用；
4. **新建会话**，在预设里选「学习陪练」，直接说你的第一条主线。

为什么做成 Agent：它有自己的一整套预设、工具和文件记忆，不只是教你怎么做的一张清单；它做事的方式会跨会话保留在你的学习空间里。完整的第一次对话示例、隐私边界、常见问题、怎么改成更适合自己的私人版，见 **[`learning-companion-agent/README.md`](learning-companion-agent/README.md)**。

---

## 安装

四条 skill 和学习陪练 Agent 分开安装。

### 四个 skill

DSH 从用户目录下的 `.dsh/skills/` 发现 skill。把各自文件夹复制进去即可，**文件夹名保持与 SKILL.md 的 name 一致**。

Windows PowerShell（在仓库根目录）：

```powershell
New-Item -ItemType Directory -Force "$HOME\.dsh\skills" | Out-Null
Copy-Item -Recurse -Force ".\animation-12-principles" "$HOME\.dsh\skills\"
Copy-Item -Recurse -Force ".\blender-cycles-preflight" "$HOME\.dsh\skills\"
Copy-Item -Recurse -Force ".\art-style-director" "$HOME\.dsh\skills\"
Copy-Item -Recurse -Force ".\intent-compiler" "$HOME\.dsh\skills\"
```

macOS / Linux：

```bash
mkdir -p ~/.dsh/skills
cp -R animation-12-principles blender-cycles-preflight art-style-director intent-compiler ~/.dsh/skills/
```

安装后在 DSH 的可用技能目录刷新确认即可。也可以不安装，直接把对应的 Markdown 当提示词资料阅读。

如果希望 `intent-compiler` 对**每条请求自动预检**，还需要把它的 README 中“DSH 自动触发”的规则复制到工作区 `AGENTS.md`。只安装 skill 时，仍可用“用需求编译器：……”手动触发。

### 学习陪练 Agent

它不走 `.dsh/skills/`。按上文「[学习陪练：安装](learning-companion-agent/README.md#安装)」的步骤操作：先运行 `node learning-companion-agent/bundle/build-preset.mjs` 生成属于你本机的 `cordis.patch.yml`，再到 DSH 的 Plugins 页添加 `learning-companion-agent/bundle` 文件夹。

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
├── blender-cycles-preflight/
│   ├── SKILL.md
│   ├── references/
│   │   ├── audit-and-color.md
│   │   ├── efficiency.md
│   │   └── passes-compositor.md
│   └── templates/
│       └── preflight-report.md
├── art-style-director/
│   ├── SKILL.md
│   ├── README.md
│   ├── LICENSE.md
│   ├── assets/                 # 50 张开放许可参考图（JPEG）
│   └── references/
│       ├── style-index.md
│       ├── style-cards/        # 25 张风格卡
│       ├── prompt-playbook.md
│       ├── sources.md
│       └── QA.md
├── intent-compiler/
│   ├── SKILL.md
│   ├── README.md
│   ├── LICENSE.md
│   ├── QA.md
│   └── references/
│       └── toolbox.md
└── learning-companion-agent/
    ├── README.md                  # 安装、使用示例、隐私、FAQ
    ├── LICENSE.md                 # 公开分发与使用边界（非开源许可）
    └── bundle/                    # 安装时选这个文件夹
        ├── package.json
        ├── prompt.md              # Agent 主规则，可改
        ├── build-preset.mjs       # 生成本机路径的 cordis.patch.yml
        ├── index.js / icon.svg
        ├── docs/
        │   ├── playbooks.md       # 方法库 A–I
        │   ├── DETAIL.md
        │   └── DETAIL.en.md
        ├── locale/
        └── templates/             # 学习空间空白模板
```

## 四个 skill 怎么配合

不用每个任务都全跑一遍，多数时候 1 个或 2 个就够：

1. **话没说清、容易理解偏**：先用 `intent-compiler` 内部理清目标、硬约束和缺口，再决定办不办、问不问。
2. **画面该长什么样**：用 `art-style-director` 选主推与备选风格，得到视觉指纹、提示词和验收点。
3. **画面怎么动**：用 `animation-12-principles` 把动作、镜头、提示词和 P0 验收定下来。
4. **Blender 正式出图/出片**：建模/试形走轻量预览；正式输出前用 `blender-cycles-preflight` 做完整审计、A/B、耗时/存储估算，经你明确确认再启动最终渲染。

四个 skill 都是独立文件夹，不存在强依赖，可以单独安装。

## 说明

- 四个 skill 以各自的 `SKILL.md` 为入口，改版时编辑对应文件夹，DSH 重新加载即可；学习陪练以 `learning-companion-agent/README.md` 和 `bundle/prompt.md` 为入口，改完要重新运行 `bundle/build-preset.mjs`。
- 本仓库是四个 skill 与学习陪练 Agent 预设的公开分发版（公开可读可用，**不是开源许可**）；**不包含**作者或任何人的个人档案、个人学习记录，也不含生成出的图片、视频、网页工程或第三方软件。学习陪练的公开版只带空白模板，`.learning-space/` 只在使用者本机生成，不会被提交。
- `art-style-director`、`intent-compiler` 和学习陪练 Agent 的原创文档许可见各自目录的 `LICENSE.md` / `README.md`；学习陪练 Agent 的边界见 [`learning-companion-agent/LICENSE.md`](learning-companion-agent/LICENSE.md)（公开可安装自用，未授予转售、再分发或再次许可）。`art-style-director` 的参考图仍遵循原始 CC0 / Pexels 许可，逐张列在 `references/sources.md`，不能把馆藏图伪称自己的原创作品或移除来源。
- `art-style-director` 的 25 张卡是 v0.1 **高频风格主库**，不是艺术史全集；画家/技法/更细分风格留待后续扩展。
- Agent 客户端对 skill 的自动发现、工具权限和文件访问能力不同；不具备本地文件/命令执行时，`blender-cycles-preflight` 只能给方案，不能真的试渲或读 `.blend`。
- 如发现某条参数在你的 Blender 版本、显卡或素材上不适用，以实测结果为准，并把复测记录补进预检报告。

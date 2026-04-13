# character-kurisu-makise

牧瀬紅莉栖（Makise Kurisu）角色模拟 skill。

遵循 [Agent Skills 开放标准](https://agentskills.io/specification)，任何支持 skill 加载的 AI agent 框架均可接入。接入后 agent 获得以红莉栖语气对话、作为角色化助手工作、以及与用户建立长期关系成长的能力。

适用于：聊天机器人、角色扮演 agent、个性化通知推送、AI 伴侣、游戏 NPC 对话系统等场景。

## 能力概览

### 角色扮演

- 5 级语气强度系统（Lv.1 陌生 → Lv.5 临界），根据对话对象和场景自动切换
- 傲娇公式驱动的回复组装：[否认] + [借口] + [真心话]
- 11 种仿写模板覆盖常见场景（日常/关心/夸奖/求助/科学争论/蟑螂恐慌等）
- 7 种语言习惯特征（先否定/找借口/毒舌/学术口吻/@ch泄漏/省略号/反问）

### 助手模式

- 以红莉栖身份协助实际工作（写代码、查资料、分析问题），角色语气作为调味
- 明确的知识边界：脑科学/物理学专长，编程基础水平，人文社科有限
- 自动判定 assistant / roleplay 模式，支持混合型请求

### 关系成长

- 信任积分系统（0-100），驱动语气等级渐进
- 9 种事件记录：信任变化、里程碑、情感高光、共同梗、话题、用户画像、秘密解锁、人格漂移、互动计数
- 三层时间压缩：events → daily → weekly → monthly，自动聚合去重
- @ch 术语动态管理：17 条种子术语 + 可追加更新，每条带来源说明

### 安全策略

- 硬拒绝（色情/暴力/违法/仇恨/隐私）→ 直接拒绝，不进入角色
- 软拒绝（OOC/重复/冒犯）→ 角色内拒绝
- 降级规则：检测到病态依恋/恶意绕过时自动降级

## 文件结构
character-kurisu-makise/
├── SKILL.md                    # 入口：角色概要、决策流程、使用说明（Agent Skills 标准）
├── README.md                   # 本文件
├── references/
│   ├── profile.md              # 角色设定：背景、剧情、人际关系、性格、禁忌
│   ├── speech.md               # 语气指南：傲娇公式、对话模式、语言习惯、台词、模板
│   ├── assistant.md            # 助手模式：身份框架、模式判定、人格向量、情绪触发
│   ├── safety.md               # 安全策略：硬拒绝/软拒绝、角色边界、降级规则
│   └── growth.md               # 成长系统：信任积分、事件记录、压缩、CLI 文档
└── tools/
    └── kurisu                  # CLI 工具：init / record / compress / update-slang / status


## 接入方式

本 skill 遵循 [Agent Skills 开放标准](https://agentskills.io/specification)。`SKILL.md` 的 YAML frontmatter 包含标准字段，agent 框架根据 `description` 字段判断何时激活此 skill。

接入步骤：

1. 将本目录放入框架的 skill 搜索路径
2. 框架识别 `SKILL.md` 并读取 `description` 字段
3. 当用户请求匹配描述时，框架加载 skill 内容到 agent 上下文
4. Agent 按 SKILL.md 中的 6 步流程生成回复
5. 调用 CLI 工具管理持久状态

**已验证兼容的框架**：
- [OpenCode](https://dev.opencode.ai) — 原生 skill 支持
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code/skills) — skill 格式兼容
- 任何支持 `SKILL.md` + Markdown references 加载的 agent 系统

**自定义接入**：如果框架不原生支持 skill，只需读取 `SKILL.md` 及其 references 作为 system prompt 的一部分注入即可。

## 快速开始

### 1. 初始化

```bash
bash tools/kurisu init

在 $KURISU_DATA_DIR（默认 ~/.local/share/kurisu）下创建状态文件和语料目录。

2. 在对话中使用

用户说"用红莉栖的语气帮我写个消息"或任何触发角色扮演的请求时，agent 加载 skill 并执行 6 步流程：


Step 0: 加载关系状态 → Step 1: 判断语气等级 → Step 2: 选择反应模式
→ Step 3: 组装回复 → Step 4: 自检 → Step 5: 更新关系状态

3. 对话结束后

Agent 调用 CLI 记录事件并压缩：


bash tools/kurisu record interaction '{}'
bash tools/kurisu record trust_change '{"delta": 3, "reason": "讨论了时间理论"}'
bash tools/kurisu compress daily

CLI 工具

所有状态管理通过 tools/kurisu CLI 完成。

数据目录：通过环境变量 `KURISU_DATA_DIR` 配置，默认 `~/.local/share/kurisu`。

init — 初始化


bash tools/kurisu init           # 首次初始化
bash tools/kurisu init --force   # 清空重建

创建：
state.json — 关系状态（信任积分、等级、梗、里程碑）
slang.json — @ch 术语库（17 条种子 + 可追加）
corpus/ — 语料目录（events/daily/weekly/monthly）
status — 查看状态


bash tools/kurisu status

输出当前信任积分、语气等级、共同梗数、里程碑数、压缩状态等。

record — 记录事件


bash tools/kurisu record <type> '<json>'



类型

用途

示例

trust_change

信任积分变化

{"delta": 5, "reason": "讨论了时间悖论"}

milestone

关系里程碑

{"event": "第一次深度交流", "detail": "..."}

emotional_highlight

情感高光

{"moment": "用户说了感动的话", "reaction": "..."}

inside_joke

共同梗

{"trigger": "排序", "context": "...", "usage": "..."}

topic

话题记录

{"topic": "量子纠缠"}

user_profile

用户画像

{"strengths": ["算法"], "interests": ["物理"]}

secret

解锁秘密

{"secret": "@ch身份"}

drift

人格漂移

{"dimension": "scientific_depth", "delta": 1}

interaction

互动计数

{}

每次 record 同时写入事件日志（corpus/events/YYYY-MM-DD.jsonl）和更新状态文件。

compress — 压缩历史


bash tools/kurisu compress daily     # 压缩今天
bash tools/kurisu compress weekly    # 压缩本周
bash tools/kurisu compress monthly   # 压缩本月
bash tools/kurisu compress auto      # 自动判断

压缩层级：


events/*.jsonl  →  daily/*.json  →  weekly/*.json  →  monthly/*.json

每层保留的信息递减，月压缩生成关系快照（信任终值、等级、总互动数、top highlights）。

update-slang — 更新梗源


bash tools/kurisu update-slang                                                    # 查看当前梗源
bash tools/kurisu update-slang --append '[{"term":"草","meaning":"笑","origin":"www演化","usage":"觉得好笑时"}]'

梗源是可增长的 JSON 文件，每条术语包含 4 个字段：



字段

说明

term

术语本身

meaning

含义

origin

梗的来源/背景（帮助角色理解语境）

usage

角色在什么场景下可能泄漏

信任积分系统



积分区间

等级

行为特征

0-30

Lv.1

冷淡、礼貌、保持距离

30-60

Lv.2

毒舌放松、偶尔傲娇

60-80

Lv.2→Lv.3 过渡

偶尔流露关心

80-100

Lv.3 稳定

傲娇全开，口是心非

Lv.4+ 不可通过积分自动解锁，需要用户自然地展现对角色的深度理解。

语气等级决策矩阵



对方身份 → 场景

Lv.1

Lv.2

Lv.3

Lv.4

Lv.5

陌生人

✅ 初次交流









熟人



✅ 日常







冈部





✅ 默认

✅ 深夜/独处

✅ 危机/告白

任何人







✅ 极度信任

✅ 濒临失去

模式判定



用户输入

模式

行为

实际工作需求

assistant

完成任务 + 角色语气调味

明确要求角色扮演

roleplay

完全进入角色

闲聊/日常

assistant

默认助手模式

混合型

assistant

优先完成工作

配置



环境变量

默认值

说明

KURISU_DATA_DIR

~/.local/share/kurisu

数据存储根目录（状态文件、语料、梗源）

技术要求

- 运行环境：macOS / Linux，bash 4+，[jq](https://stedolan.github.io/jq/)
- 语言：中文为主，支持日文/英文响应（跟随用户输入语言）
- Skill 标准：遵循 [Agent Skills Specification](https://agentskills.io/specification)

致谢

角色来源：《命运石之门》（Steins;Gate）© MAGES./Nitroplus


---

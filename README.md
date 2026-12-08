<p align="center">
  <img src="assets/logo.png" width="128" height="128" alt="Yagami Mugi UI" />
</p>

<h1 align="center">Yagami Mugi UI</h1>

<p align="center">
  给 Antigravity、Claude Code、Codex 和 DeepSeek Harness 用的前端 UI 与高密度 PPT 设计大礼包（完整自带 14 个 Skill + 1 个独立评审 Agent）。
</p>

---

直接让模型写前端或做 PPT，翻车的原因大多差不多：

- 需求还没问明白就开始写代码，靠猜把空白全填成默认模板。
- 字体千篇一律，英文翻来覆去是 `Inter`、`Space Grotesk`、`Playfair Display` 配奶油底，中文裸上系统黑体。
- 做出来的 PPT 满屏大白边，一页三行空话，右下角空得能停航母。
- 文案全是「不仅……而且……」「全面赋能」「一站式闭环」。
- 不分文化语境，给中文财经页画绿涨红跌，按英文行高排中文正文，或者忘了 RTL 镜像和韩文不断词。

**Yagami Mugi UI** 把社区里几套最好用的设计、追问、工程和去 AI 味 Skill **完整打包进同一个插件**，再用一套主控流串起来。装这一个包就全部自带，不需要再去逐个找源仓库拼装。

## 内置的 14 个 Skill 与 1 个 Agent

### 主控与增强层（5 个 Skill + 1 个 Agent）

| 名称 | 作用 |
| :--- | :--- |
| `ui-design-studio` | 6 阶段总控流水线，负责串起全套内置 Skill 与自喂提示词合约 |
| `ui-grill-and-prompt` | 融合 `grill-me` 决策树逐轮追问、可追问/不可追问边界与自喂提示词编译 |
| `ui-typography-culture` | 简中 / 繁中 / 日文 / 韩文 / 欧美 / 阿拉伯 RTL 字体搭配表与跨文化设计矩阵 |
| `ppt-dense-deck` | 少留白高密度 16:9 PPT 规范（75%–85% 内容填充、零空象限、12 套网格蓝图） |
| `ui-final-polish` | 交差前质检门：中英文案去 AI 味、截图减法清单、现代 Web/React 核查与 `DESIGN.md` 沉淀 |
| `agents/ui-critic.md` | 独立新上下文的挑刺评审子代理，对照合约查字体、文化、AI 味与 PPT 密度 |

### 完整自带的原版 Skill（9 个，开箱即用）

| 名称 | 原版自带内容 |
| :--- | :--- |
| `ui-ux-pro-max` | 完整本地检索脚本 `scripts/search.py` 与 CSV/JSON 数据库（79 套风格、192 套行业配色、74 套字体、119 条 UX 规范、22 种技术栈） |
| `impeccable` | 完整页面模式、工艺底线、方向抽签脚本与 20+ 份细分命令参考文档 |
| `vercel-react-best-practices` | Vercel 工程团队 8 大类共 70 条完整 React / Next.js 性能优化规则文件 |
| `modern-web-guidance` | 原生 HTML / CSS / DOM 现代规范实时查询与回退约束流程 |
| `slides` | 15 种商业/技术演示文稿叙事弧、文案公式与 Chart.js 模板 |
| `de-slop` | 截图逐项减法清单与用户审美纠偏写入 `DESIGN.md` 机制 |
| `humanizer` | 英文去 AI 味 26 条完整改写规则 |
| `humanizer-zh` | 中文去 AI 味 31 条完整改写规则 |
| `grill` | 5 档追问强度与结构化决策记录规则 |

## 工作流

接到页面、组件、设计系统或 HTML/PPT 任务后，插件按六个阶段推进：

1. **先读现场再追问 (`ui-grill-and-prompt` + `grill`)**
   先读仓库里的 `package.json`、`DESIGN.md` 和现有样式，能自己查清楚的不问你。剩下的按决策树分轮追问，把受众、文化语境、使用场景、信息密度和「绝对不想长什么样」问实。聊到纯视觉直觉这种靠文字说不清的问题时自动停问，转进方案阶段。
2. **先给自己写一份硬约束提示词 (`ui-design-studio` + `ui-ux-pro-max`)**
   对话拉长之后，模型容易滑回统计平均值。动笔前插件会调内置 `ui-ux-pro-max` 检索数据，编译一份内部设计合约（Self-Prompt Contract），把页面模式、字体组合、色彩策略、留白上限、文案禁词和工程底线写死，再交给自己或子代理照着执行。
3. **出 2–3 套真正不同的方案让你选 (`impeccable` + `ui-typography-culture`)**
   每次给出 2 到 3 套在视觉世界观、字体组合和布局结构上都拉开差距的方案，而不是同一副骨架换三套颜色。你可以直接选、混搭（比如 A 的网格配 B 的字体），或者让它换个方向重出。
4. **字体变化与跨文化适配 (`ui-typography-culture`)**
   拆开 Display、正文、等宽数字三组声部，避开常见 AI 默认字体；同步处理不同地区的色彩语义（如中港台日金融红涨绿跌、韩国红涨蓝跌、欧美绿涨红跌）、信息密度习惯和数字日期单位。
5. **少留白高密度 PPT (`ppt-dense-deck` + `slides`)**
   做 16:9 HTML 演示文稿或 `.pptx` 时，默认把有效结构化内容填充控制在 75%–85%，留白压在 15%–25% 以内。每页顶部写结论型 Action Title，四个象限不留死区，相邻两页不重复同一套网格，正文配 Chart.js 图表、表格或 SVG 结构图，并自带 16:9 精准打印 PDF 样式。
6. **落地与交差前质检 (`modern-web-guidance` + `vercel-react-best-practices` + `ui-final-polish` + `ui-critic`)**
   写代码阶段查最新现代 Web 规范并对照 70 条 React/Next.js 性能规则。交差前过两道减法：用 `humanizer` / `humanizer-zh` 清文案套话，用 `de-slop` + `impeccable` 截图删掉多余眉标/发光/嵌套卡片/emoji 图标，最后交给独立子代理 `ui-critic` 对照合约挑刺。你每次提的审美意见会记进项目根目录的 `DESIGN.md`，下次不用重复交代。

## 安装

仓库同时维护了四个客户端的清单文件，按你正在用的环境选一条即可。

### Antigravity

克隆到全局插件目录（不需要重启，下一轮对话自动加载全部 14 个 Skill 和 `ui-critic`）：

```bash
git clone https://github.com/yuchengdagongzi/yagami-mugi-ui.git ~/.gemini/config/plugins/yagami-mugi-ui
```

Windows PowerShell：

```powershell
git clone https://github.com/yuchengdagongzi/yagami-mugi-ui.git "$HOME\.gemini\config\plugins\yagami-mugi-ui"
```

### Claude Code

在 Claude Code 里通过内置插件市场安装：

```text
/plugin marketplace add yuchengdagongzi/yagami-mugi-ui
/plugin install yagami-mugi-ui@yagami-mugi-ui
```

### Codex

仓库根目录带 `.codex-plugin/plugin.json` 和标准 `skills/` 目录。可以用 `skills` CLI 直接安装全部 14 个技能：

```bash
npx skills add yuchengdagongzi/yagami-mugi-ui
```

也可以克隆到本地后在 `~/.codex/config.toml` 中按 Codex 插件目录挂载。

### DeepSeek Harness (DSH)

方式一：作为 DSH bundle 插件挂载到指定 profile（内置 `.dsh-plugin/cordis.patch.yml`，走独立 `bundledSkillDir`，不会覆盖原有本地技能目录，且无构建步骤）：

```bash
dsh plugin --profile <你的profile名> add github:yuchengdagongzi/yagami-mugi-ui
```

方式二：直接用通用技能方式装进项目 `.agents/skills` 或全局 `~/.dsh/skills`：

```bash
npx skills add yuchengdagongzi/yagami-mugi-ui
```

## 常用起手方式

安装后不需要记命令名，直接按正常需求说就行：

- 做一个完整页面或应用：`帮我做一个面向国内医疗 B2B 客户的数据看板，先追问清楚再给我 3 套风格不同的方案`
- 做高密度演示文稿：`做一份 10 页的 Q3 业务复盘 HTML PPT，少留白、结论先行，配好图表`
- 只改现有页面的 AI 味：`这个页面一眼像 AI 生成的，按 ui-final-polish 给视觉和文案都做一轮减法`
- 只理需求不动手：`先别写代码，用 ui-grill-and-prompt 拷打一下我的改版思路`

## 目录结构

```text
yagami-mugi-ui/
├── assets/                           # 正方形 PNG 图标与原图
├── plugin.json                       # Antigravity / Agent Plugins 通用清单
├── package.json                      # DeepSeek Harness bundle 入口
├── AGENTS.md                         # Codex / DSH 规则入口
├── CLAUDE.md                         # Claude Code 规则入口
├── .antigravity-plugin/plugin.json   # Antigravity 清单副本
├── .claude-plugin/                   # Claude Code 插件与 marketplace 清单
├── .codex-plugin/plugin.json         # Codex 插件清单
├── .dsh-plugin/cordis.patch.yml      # DeepSeek Harness Cordis 技能挂载补丁
├── rules/AGENTS.md                   # Antigravity 插件随启规则
├── agents/ui-critic.md               # 独立挑刺评审子代理
├── THIRD_PARTY_NOTICES.md            # 内置第三方开源技能协议声明
└── skills/                           # 完整自带 14 个 Skill（5 个主控增强 + 9 个原版全套）
    ├── ui-design-studio/
    ├── ui-grill-and-prompt/
    ├── ui-typography-culture/
    ├── ppt-dense-deck/
    ├── ui-final-polish/
    ├── ui-ux-pro-max/
    ├── impeccable/
    ├── vercel-react-best-practices/
    ├── modern-web-guidance/
    ├── slides/
    ├── de-slop/
    ├── humanizer/
    ├── humanizer-zh/
    └── grill/
```

## 开源协议与致谢

本仓库自研编排部分采用 [MIT](LICENSE) 协议；完整内置的 9 个上游开源 Skill 保留其原版协议与署名，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

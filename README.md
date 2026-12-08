<p align="center">
  <img src="assets/logo.png" width="128" height="128" alt="Yagami Mugi UI" />
</p>

<h1 align="center">Yagami Mugi UI</h1>

<p align="center">
  给 Antigravity、Claude Code、Codex 和 DeepSeek Harness 用的前端 UI 与高密度 PPT 设计插件。
</p>

---

直接让模型写前端或做 PPT，翻车的原因大多差不多：

- 需求还没问明白就开始写代码，靠猜把空白全填成默认模板。
- 字体千篇一律，英文翻来覆去是 `Inter`、`Space Grotesk`、`Playfair Display` 配奶油底，中文裸上系统黑体。
- 做出来的 PPT 满屏大白边，一页三行空话，右下角空得能停航母。
- 文案全是「不仅……而且……」「全面赋能」「一站式闭环」。
- 不分文化语境，给中文财经页画绿涨红跌，按英文行高排中文正文，或者忘了 RTL 镜像和韩文不断词。

**Yagami Mugi UI** 把几套在社区里跑通的设计、追问、工程和去 AI 味工作流合进同一个仓库，按一套固定顺序约束模型干活。它可以独立运行；如果你本机还装了 `ui-ux-pro-max`、`impeccable`、`modern-web-guidance`、`vercel-react-best-practices` 等同类技能，会自动协同调用。

## 工作流

每次接到界面、设计系统或 HTML/PPT 任务，插件会按六个阶段推进：

1. **先读现场再追问 (`ui-grill-and-prompt`)**
   先读仓库里的 `package.json`、`DESIGN.md` 和现有样式，能自己查清楚的不问你。剩下的按决策树分轮追问，把受众、文化语境、使用场景、信息密度和「绝对不想长什么样」问实。聊到纯视觉直觉这种靠文字说不清的问题时自动停问，转进方案阶段。
2. **先给自己写一份硬约束提示词 (`ui-design-studio`)**
   对话拉长之后，模型容易滑回统计平均值。动笔前插件会先编译一份内部设计合约（Self-Prompt Contract），把页面模式、字体组合、色彩策略、留白上限、文案禁词和工程底线写死，再交给自己或子代理照着执行。
3. **出 2–3 套真正不同的方案让你选**
   每次给出 2 到 3 套在视觉世界观、字体组合和布局结构上都拉开差距的方案，而不是同一副骨架换三套颜色。你可以直接选、混搭（比如 A 的网格配 B 的字体），或者让它换个方向重出。
4. **字体变化与跨文化适配 (`ui-typography-culture`)**
   内置简体中文、繁体中文、日文、韩文、欧美和阿拉伯语 RTL 的字体搭配与排版参数，拆开 Display、正文、等宽数字三组声部；同步处理不同地区的色彩语义（如中港台日金融红涨绿跌、韩国红涨蓝跌、欧美绿涨红跌）、信息密度习惯和数字日期单位。
5. **少留白高密度 PPT (`ppt-dense-deck`)**
   做 16:9 HTML 演示文稿或 `.pptx` 时，默认把有效结构化内容填充控制在 75%–85%，留白压在 15%–25% 以内。每页顶部写结论型 Action Title，四个象限不留死区，相邻两页不重复同一套网格，正文配 Chart.js 图表、表格或 SVG 结构图，并自带 16:9 精准打印 PDF 样式。
6. **落地与交差前质检 (`ui-final-polish` + `ui-critic`)**
   写代码阶段查 `modern-web-guidance`（现代原生 HTML/CSS/ARIA）并套用 React/Next.js 性能规则。交差前过两道减法：中英文文案去套话、截图逐项删掉多余眉标/发光/嵌套卡片/emoji 图标，最后交给独立子代理 `ui-critic` 对照合约挑刺。你每次提的审美意见会记进项目根目录的 `DESIGN.md`，下次不用重复交代。

## 安装

仓库同时维护了四个客户端的清单文件，按你正在用的环境选一条即可。

### Antigravity

把仓库克隆到全局插件目录（不需要重启，下一轮对话自动加载）：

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

仓库根目录带 `.codex-plugin/plugin.json` 和标准 `skills/` 目录。可以用 `skills` CLI 直接安装技能：

```bash
npx skills add yuchengdagongzi/yagami-mugi-ui
```

也可以克隆到本地后在 `~/.codex/config.toml` 中按 Codex 插件目录挂载。

### DeepSeek Harness (DSH)

方式一：作为 DSH bundle 插件挂载到指定 profile（内置 `.dsh-plugin/cordis.patch.yml`，走独立 `bundledSkillDir`，不会覆盖你原有的本地技能目录，且无构建步骤）：

```bash
dsh plugin --profile <你的profile名> add github:yuchengdagongzi/yagami-mugi-ui
```

方式二：直接用通用技能方式装进项目 `.agents/skills` 或全局 `~/.dsh/skills`：

```bash
npx skills add yuchengdagongzi/yagami-mugi-ui
```

## 目录说明

```text
yagami-mugi-ui/
├── assets/
│   ├── logo.png                      # 图标（正方形 PNG，用于各客户端卡片与 README）
│   └── logo.jpg                      # 原图
├── plugin.json                       # Antigravity / Agent Plugins 通用清单
├── package.json                      # DeepSeek Harness bundle 入口
├── AGENTS.md                         # Codex / DSH 规则入口
├── CLAUDE.md                         # Claude Code 规则入口
├── .antigravity-plugin/plugin.json   # Antigravity 清单副本
├── .claude-plugin/                   # Claude Code 插件与 marketplace 清单
├── .codex-plugin/plugin.json         # Codex 插件清单
├── .dsh-plugin/cordis.patch.yml      # DeepSeek Harness Cordis 技能挂载补丁
├── rules/AGENTS.md                   # Antigravity 插件随启规则
├── agents/ui-critic.md               # 独立视觉、文案与工程挑刺子代理
└── skills/
    ├── ui-design-studio/             # 主控 6 阶段流水线 + 自喂提示词模板 + 协同映射
    ├── ui-grill-and-prompt/          # 决策树逐轮追问与自喂提示词编译
    ├── ui-typography-culture/        # 多语种字体搭配表与跨文化设计矩阵
    ├── ppt-dense-deck/               # 少留白高密度 16:9 PPT 规范与 12 套布局蓝图
    └── ui-final-polish/              # 文案去 AI 味、视觉 de-slop、现代 Web/React 核查
```

## 常用起手方式

安装后不需要记命令名，直接按正常需求说就行：

- 做一个完整页面或应用：`帮我做一个面向国内医疗 B2B 客户的数据看板，先追问清楚再给我 3 套风格不同的方案`
- 做高密度演示文稿：`做一份 10 页的 Q3 业务复盘 HTML PPT，少留白、结论先行，配好图表`
- 只改现有页面的 AI 味：`这个页面一眼像 AI 生成的，按 ui-final-polish 给视觉和文案都做一轮减法`
- 只理需求不动手：`先别写代码，用 ui-grill-and-prompt 拷打一下我的改版思路`

## 可选协同工具

本插件不强制依赖外部脚本，但如果你的环境里装了下面这些工具，工作流会自动借用它们：

- `npx modern-web-guidance@latest`：写弹窗、表格、锚点定位、容器查询、表单校验前查最新原生 Web 规范。
- `ui-ux-pro-max`：提供本地行业配色、字体、图表与技术栈检索。
- `impeccable`：提供项目上下文扫描、方向抽签和设计审查命令。
- `vercel-react-best-practices`：React / Next.js 瀑布流、包体积与渲染优化细则。

## 参考与致谢

这个合集的思路整理自以下开源项目与实践：

- [mattpocock/skills](https://github.com/mattpocock/skills)：`grill-me` 决策树追问与可追问边界
- [pbakaus/impeccable](https://impeccable.style)：页面模式划分、工艺底线与反默认模板思路
- `ui-ux-pro-max`：多领域设计数据检索结构
- `modern-web-guidance` 与 `vercel-react-best-practices`：现代 Web 平台能力与 React 工程规范
- `de-slop`：截图减法清单与 `DESIGN.md` 审美纠偏沉淀
- [blader/humanizer](https://github.com/blader/humanizer) 与 [Humanizer-zh](https://github.com/op7418/Humanizer-zh)：中英文去 AI 味写作规则
- `slides`：演示文稿叙事弧与 Chart.js 集成模式

## License

[MIT](LICENSE)

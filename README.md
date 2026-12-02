# buffett-shareholder-letters

> 把巴菲特 1965—2024 年致股东信压缩成一套可被 AI 直接调用的投资判断框架。

一个 Agent Skill 知识库。安装后，AI 在回答价值投资、资本配置、护城河、浮存金、经济商誉等问题时，会按信中原文框架作答，并给出年份出处，而不是凭泛泛印象生成内容。

## 来源与版权（先读这一节）

本技能整理自「老王的价投人生」公众号发布的《巴菲特致股东的信全集（1965—2024）》中英对照逐字翻译，巴芒研习社团队 2024 年译校。

- 原始汇总文章：https://mp.weixin.qq.com/s/gb_DSms9_vj099Bp9mZWQw
- 原信及译校文本版权归原作者与发布方所有。
- **本仓库不包含原信全文，也不包含逐篇抓取的中间文件。** 只包含对原信的提炼：框架索引、时代章节笔记、术语表、决策规则、速查表，以及带年份的短引用。
- 如需阅读完整原信，请通过上方链接访问原始发布方。
- 本仓库采用 CC BY-NC-SA 4.0：非商业使用、署名、相同方式共享。

若你认为任何内容超出合理使用边界，请提 issue，我会立即移除。

## 能做什么

| 场景 | 示例提问 | 调用文件 |
|---|---|---|
| 框架问答 | 「浮存金成本怎么判断？」 | SKILL.md → ch03 |
| 年份检索 | 「1977 年他提了哪四条收购标准？」 | chapters/ch02 |
| 阶段梳理 | 「大稳健时期（1984—1999）在讲什么？」 | chapters/ch03 |
| 术语解释 | 「什么是透视收益？」 | glossary.md |
| 决策辅助 | 「用巴菲特的框架审视这家公司」 | patterns.md + cheatsheet.md |
| 反模式检查 | 「我这个逻辑有什么巴菲特会反对的地方？」 | patterns.md 反模式清单 |

## 文件结构

```
buffett-shareholder-letters/
├── SKILL.md                  # 入口：14 个核心框架 + 章节/主题索引
├── chapters/
│   ├── ch01-era-1965-1972.md # 最美的时光：便宜货、承保纪律、回购
│   ├── ch02-era-1973-1983.md # 滞胀时期：内在价值、经济商誉
│   ├── ch03-era-1984-1999.md # 大稳健时期：浮存金、护城河、透视收益
│   ├── ch04-era-2000-2012.md # 危情时期：衍生品、资本配置、悲观买入
│   └── ch05-era-2013-2024.md # 科技黄金期：合理价格买优秀企业
├── glossary.md               # 23 个术语，均标年份
├── patterns.md               # 13 条可操作决策规则 + 反模式
├── cheatsheet.md             # 一句话框架、阶段速览、六步决策顺序、数据锚点
├── examples/                 # 使用示例
├── LICENSE                   # CC BY-NC-SA 4.0
├── CONTRIBUTING.md
├── CHANGELOG.md
└── SECURITY.md
```

## 安装

### WorkBuddy

项目级（仅当前项目）：

```bash
git clone https://github.com/Cheng2020qian/buffett-shareholder-letters.git
cp -r buffett-shareholder-letters <你的项目>/.workbuddy/skills/buffett-shareholder-letters
```

用户级（所有项目可用）：复制到 `~/.workbuddy/skills/`；Windows 下为 `D:\.workbuddy-ai\skills\`。

项目级技能可能要新开会话才会被识别。

### Claude Code

复制到项目 `.claude/skills/buffett-shareholder-letters/`。

### 通用

把整个目录放到你所用 Agent 的 skills 目录即可。核心只有 `SKILL.md` + 它引用的 Markdown 文件，无代码依赖。

## 用法

安装后直接问相关问题即可自动触发；也可显式指定：

> 用 buffett-shareholder-letters skill，按 P1 企业筛选漏斗分析这家公司。

无参数加载时返回核心框架索引。完整示例见 [examples/](examples/)。

## 已知限制

源文抓取时存在缺口，本技能**不把残缺内容当作完整原意**：

- 1978、2001 两篇正文未抓到，仅有题录。
- 1988—2020 共 31 篇正文在中段截断，章节中只提取已抓取部分。

本技能是知识库，不含实时行情，也不替你自动计算估值。所有投资判断请自行核实并自负盈亏。

## 贡献

欢迎补充缺漏年份、修正引文年份、增加示例。见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 许可证

[CC BY-NC-SA 4.0](LICENSE) — 署名、非商业、相同方式共享。原信译校文本版权归原作者及发布方，不在本仓库授权范围内。

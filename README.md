# 🦞 AI 顶级交易员 · Trading Analyst

> 多智能体股票分析系统。输入一只股票名/代码，输出交易信号 + 置信度 + 关键价位 + 分化建议。

## 一句话用法

```
在支持 SKILL.md 的 AI Agent（Hermes、Claude Code、Codex、Cursor、OpenClaw 等）中直接说：

"帮我看看 贵州茅台"
"分析一下 江丰电子"
"快速扫一眼 AAPL"
"用 Serenity 视角分析 西部材料"
```

Agent 会自动加载 `skills/trading-analyst/SKILL.md` 中的分析框架，按流程执行。

## 支持的 Agent

| Agent | 安装方式 |
|:---|---|
| **Hermes Agent** | 已经自动扫描 `skills/trading-analyst/SKILL.md` |
| **Claude Code** | `/plugin marketplace add alin200601-cloud/skills/trading-analyst` |
| **Codex** | 自然语言引用，或按 README 指引配置 |
| **Cursor** | `/add-plugin trading-analyst` |
| **OpenClaw** | `openclaw skills install alin200601-cloud/skills/trading-analyst` |

> 对本仓库的 Agent 来说，SKILL.md 就是它的使用说明书——直接读就行了。

## 目录结构

```
skills/
└── trading-analyst/
    ├── SKILL.md                        # 主文件（Agent 自动读取）
    ├── references/
    │   └── uzi-skill-workarounds.md    # UZI-Skill 已知问题和变通方案
    └── scripts/                        # （规划中）辅助脚本
```

## 分析框架

```
Phase 1 · 数据采集（1分钟）
  ├─ ① 实时行情（多源交叉验证）
  ├─ ② 日线技术数据（量价分析）
  ├─ ③ 最新新闻（附链接）
  ├─ ④ 基本面数据
  └─ ⑤ 特殊事件检查

Phase 2 · 多智能体分析
  ├─ 📊 基本面分析师
  ├─ 📰 新闻情绪分析师
  ├─ 📈 技术面分析师（含量价）
  └─ 🔬 Serenity 卡位分析师

Phase 3 · Bull 🆚 Bear 辩论

Phase 4 · 交易信号输出
  ├─ 关键价位区分析
  ├─ 分化建议（持有者/观望者）
  └─ 最终信号卡片
```

## 数据来源

| 数据 | 来源 |
|:---|---|
| A股实时行情 | akshare + 雪球/Moomoo |
| 美股/港股 | yfinance + web_search |
| 日线技术数据 | akshare(A股) / yfinance(美股) |
| 新闻 | 21经济/东方财富/雪球 |
| 深度分析 | UZI-Skill（可选） |

## 风险提示

- 本系统提供的是**信息分析工具**，不构成投资建议
- 所有数据来自公开API，可能存在延迟
- 投资有风险，入市需谨慎

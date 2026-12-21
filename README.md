# Mailman Cloud Automations

该私有仓库用于持久化从 Grok Bot（`Mailman`）迁移到 **Antigravity Cloud Automations** 的每日监控任务追踪名单（`watchlists/`）与增量基线（`baselines/`）。所有定时任务在 Google 托管的云端环境中独立运行，无需保持本机开机。

## 目录结构

```text
.
├── AGENTS.md                                  # 云端定时任务自动加载的共享执行与基线写回规范
├── README.md                                  # 本说明文档
├── source-export/
│   └── grok-bot-routines-export.json          # Grok Bot 原始只读导出备份
├── watchlists/
│   └── x-ai-66-accounts.md                    # 80 个唯一 AI 高信号 X 账号清单（原 66 + OpenAI/Anthropic 员工扩展）
└── baselines/
    ├── hardware-prices/
    │   ├── last-state.json                    # 内存/硬盘价格最新基线及 17 个粉象比价跟踪链接
    │   └── baseline-2026-12-20.json           # 2026-12-20 每日价格快照
    ├── china-adr-earnings.json                # 盯主要中概股财报
    ├── deepseek-news.json                     # 盯 DeepSeek 新闻
    ├── x-llm-daily.json                       # X 大模型每日精选
    ├── anzhu-social-watch.json                # 安住发布后社媒盯盘
    ├── x-jailbreak-hot.json                   # 盯 X 上 Jailbreak 热门帖
    ├── ai-66-accounts.json                    # 盯 AI 66 账号
    ├── novelai-image-engine.json              # 盯 NovelAI 生图引擎
    ├── zillow-watch.json                      # 盯 Zillow 进展与解读
    ├── openai-dots.json                       # 盯 OpenAI Dots 进展与解读
    ├── meta-muse.json                         # 盯 Meta MUSE 进展与解读
    ├── personal-agent-podcasts.json           # 盯 personal agent 新播客
    └── philosophy-cogsci-blogs.json           # 盯哲学与认知科学博主
```

## 已迁移的 13 条云端定时任务

全部任务默认配置：**时区 `Asia/Shanghai`**、**模型档位 `Flash`**、**每次运行独立新对话**、**初始状态 `Active`（启用）**。

| 每日时间 (`Asia/Shanghai`) | Cron | 任务名称 | 基线文件 | 依赖名单 |
|---|---|---|---|---|
| `10:30` | `30 10 * * *` | 盯主要中概股财报 | `baselines/china-adr-earnings.json` | — |
| `10:45` | `45 10 * * *` | 盯 DeepSeek 新闻 | `baselines/deepseek-news.json` | — |
| `10:51` | `51 10 * * *` | X 大模型每日精选 | `baselines/x-llm-daily.json` | — |
| `11:00` | `0 11 * * *` | 安住发布后社媒盯盘 | `baselines/anzhu-social-watch.json` | — |
| `11:08` | `8 11 * * *` | 盯 X 上 Jailbreak 热门帖 | `baselines/x-jailbreak-hot.json` | — |
| `11:15` | `15 11 * * *` | 盯 AI 66 账号 | `baselines/ai-66-accounts.json` | `watchlists/x-ai-66-accounts.md` |
| `11:22` | `22 11 * * *` | 盯 NovelAI 生图引擎 | `baselines/novelai-image-engine.json` | — |
| `11:29` | `29 11 * * *` | 盯 Zillow 进展与解读 | `baselines/zillow-watch.json` | — |
| `11:36` | `36 11 * * *` | 盯 OpenAI Dots 进展与解读 | `baselines/openai-dots.json` | — |
| `11:43` | `43 11 * * *` | 盯 Meta MUSE 进展与解读 | `baselines/meta-muse.json` | — |
| `11:50` | `50 11 * * *` | 盯 personal agent 新播客 | `baselines/personal-agent-podcasts.json` | — |
| `11:57` | `57 11 * * *` | 盯哲学与认知科学博主 | `baselines/philosophy-cogsci-blogs.json` | — |
| `12:05` | `5 12 * * *` | 盯内存与硬盘价格趋势 | `baselines/hardware-prices/last-state.json` | 同左（含 17 个 `tracked_retail_urls`） |

> 注：原 Grok Bot 中的「盯 Grok Bot changelog」（`38 10 * * *`）已按要求跳过，未迁移。

## 日常维护

- **增减 AI X 跟踪账号**：直接编辑 `watchlists/x-ai-66-accounts.md` 并推送到 `main`，次日 `11:15` 自动生效。
- **调整硬件零售跟踪商品页**：直接更新 `baselines/hardware-prices/last-state.json` 中的 `tracked_retail_urls` 并推送到 `main`，次日 `12:05` 自动生效。
- **启停或立即测试任务**：在 Antigravity 左侧 **Automations** 面板中可随时暂停、恢复、调整模型档位或点击 **Run Now** 手动测试。

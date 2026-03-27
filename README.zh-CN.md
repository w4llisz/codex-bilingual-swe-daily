# Codex Bilingual SWE Daily

[English](./README.md) | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

这是一个 Codex skill，用来练习软件工程工作场景中的自然英语和日语表达。

`bilingual-swe-daily` 面向已经有一定基础、但希望在真实团队沟通里说得更自然的开发者，而不是做教材式语言练习。

## 覆盖场景

- standup / 站会
- Slack 消息
- 1:1 和会议表达
- 代码评审评论
- 提问、求助、汇报 blocker
- 礼貌表达不同意见
- 和同事的轻松闲聊

## 特点

- 一个 skill 同时支持英语模式和日语模式
- 使用每日练习结构：表达卡片、情境挑战、自然 vs 不自然对比
- 场景聚焦软件工程团队，而不是泛化商务英语或教材日语
- 支持 session log，方便连续练习
- 英语和日语各自有独立表达库

## 仓库结构

```text
codex-bilingual-swe-daily/
├── README.md
├── README.zh-CN.md
├── README.ja.md
├── LICENSE
├── .gitignore
├── examples/
│   └── example-prompts.md
└── skills/
    └── bilingual-swe-daily/
        ├── SKILL.md
        ├── agents/
        │   └── openai.yaml
        └── references/
            ├── expressions-bank.md
            └── japanese-expressions-bank.md
```

## 安装

### 方式 1：手动安装

把 `skills/bilingual-swe-daily` 复制到本地 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R skills/bilingual-swe-daily ~/.codex/skills/
```

然后重启 Codex。

### 方式 2：使用 Codex 自带安装脚本

如果这个仓库已经发布到 GitHub：

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo <你的 GitHub 用户名>/codex-bilingual-swe-daily \
  --path skills/bilingual-swe-daily
```

然后重启 Codex。

## 使用方式

安装后，可以直接这样调用：

- `用 bilingual-swe-daily 帮我练 standup 英语`
- `用 bilingual-swe-daily 帮我练会议日语`
- `用 bilingual-swe-daily 帮我把这段 Slack 消息改成更自然的日语`
- `用 bilingual-swe-daily 帮我把这条 PR 评论改成更自然的英语`

更多示例见 `examples/example-prompts.md`。

## 适合谁

这个 skill 适合已经能基本沟通，但想进一步提升以下能力的开发者：

- 表达更自然
- 语气更协作
- 少一点“翻译腔”
- 更像真实软件团队里的工程师

## License

本项目使用 MIT License。

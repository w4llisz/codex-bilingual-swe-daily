# Codex Bilingual SWE Daily

[English](./README.md) | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

A Codex skill for practicing natural English and Japanese in software engineering work contexts.

`bilingual-swe-daily` helps intermediate learners sound more natural in real team communication instead of textbook exercises.

## What It Covers

- Standups
- Slack messages
- 1:1s and meetings
- Code review comments
- Asking for help and raising blockers
- Polite disagreement and pushback
- Casual small talk with teammates

## Highlights

- One skill with both English mode and Japanese mode
- Daily practice structure with expression cards, situation challenges, and natural-vs-unnatural comparisons
- Software-engineering-specific scenarios instead of generic business language drills
- Lightweight session logs for continuity across sessions
- Separate reference banks for English and Japanese expressions

## Repository Structure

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

## Install

### Option 1: Manual install

Copy `skills/bilingual-swe-daily` into your local Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/bilingual-swe-daily ~/.codex/skills/
```

Then restart Codex.

### Option 2: Install with the Codex skill installer

If this repository is published on GitHub:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo <your-github-user>/codex-bilingual-swe-daily \
  --path skills/bilingual-swe-daily
```

Then restart Codex.

## Usage

After installation, call the skill explicitly in prompts such as:

- `Use bilingual-swe-daily to help me practice English for standups`
- `Use bilingual-swe-daily to help me practice Japanese for meetings`
- `Use bilingual-swe-daily to rewrite this Slack message in more natural Japanese`
- `Use bilingual-swe-daily to make this PR comment sound more natural in English`

More prompt examples are available in `examples/example-prompts.md`.

## Who This Is For

This skill is designed for intermediate learners who already work in English or Japanese sometimes, but want to sound:

- more natural
- more collaborative
- less translated
- more like a real software engineer on a team

## License

This project is released under the MIT License.

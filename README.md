# Codex Bilingual SWE Daily

A Codex skill for practicing natural English or Japanese in software engineering work contexts.

This skill is designed for intermediate learners who want to sound more natural in:

- standups
- Slack messages
- 1:1s and meetings
- code review comments
- asking for help or raising blockers
- polite disagreement
- casual small talk with teammates

## Features

- English and Japanese modes in one skill
- Daily practice format with expression cards, situation challenges, and natural-vs-unnatural comparisons
- Software-engineering-specific scenarios instead of textbook language drills
- Session log format for lightweight progress tracking
- Separate reference banks for English and Japanese expressions

## Repository Structure

```text
codex-bilingual-swe-daily/
├── README.md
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

### Option 2: Install with Codex skill installer

If this repository is published on GitHub, install it with:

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

More examples are in `examples/example-prompts.md`.

## Publish to GitHub

From inside `codex-bilingual-swe-daily/`:

```bash
git init
git add .
git commit -m "feat: add bilingual codex skill for SWE language practice"
```

Then create a GitHub repository and push it:

```bash
git branch -M main
git remote add origin git@github.com:<your-github-user>/codex-bilingual-swe-daily.git
git push -u origin main
```

## License

This project is released under the MIT License.

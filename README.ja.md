# Codex Bilingual SWE Daily

[English](./README.md) | [简体中文](./README.zh-CN.md) | [日本語](./README.ja.md)

これは、ソフトウェアエンジニアの実務コミュニケーションにおける自然な英語と日本語を練習するための Codex skill です。

`bilingual-swe-daily` は、基礎はあるものの、実際のチームコミュニケーションでより自然に話したい・書きたい中級学習者向けに作られています。

## 対応する場面

- スタンドアップ
- Slack メッセージ
- 1on1 や会議
- コードレビューコメント
- 質問、相談、blocker の共有
- 丁寧な反対意見や提案
- チームメンバーとの軽い雑談

## 特徴

- 1つの skill で英語モードと日本語モードの両方に対応
- 表現カード、シチュエーション課題、不自然 vs 自然の比較を組み合わせた日次練習
- 一般的なビジネス表現ではなく、ソフトウェア開発の現場に寄せた内容
- session log によって継続練習しやすい
- 英語用と日本語用の表現リファレンスを分けて収録

## リポジトリ構成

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

## インストール

### 方法 1: 手動インストール

`skills/bilingual-swe-daily` をローカルの Codex skills ディレクトリにコピーします。

```bash
mkdir -p ~/.codex/skills
cp -R skills/bilingual-swe-daily ~/.codex/skills/
```

その後、Codex を再起動してください。

### 方法 2: Codex の skill installer を利用

このリポジトリを GitHub に公開している場合:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo <GitHubユーザー名>/codex-bilingual-swe-daily \
  --path skills/bilingual-swe-daily
```

その後、Codex を再起動してください。

## 使い方

インストール後、次のように明示的に呼び出せます。

- `Use bilingual-swe-daily to help me practice English for standups`
- `Use bilingual-swe-daily to help me practice Japanese for meetings`
- `Use bilingual-swe-daily to rewrite this Slack message in more natural Japanese`
- `Use bilingual-swe-daily to make this PR comment sound more natural in English`

その他の例は `examples/example-prompts.md` を参照してください。

## 想定ユーザー

この skill は、すでにある程度は英語や日本語で仕事をしているものの、次の点を改善したいエンジニア向けです。

- より自然な表現を使いたい
- より協調的なトーンで話したい
- 直訳っぽさを減らしたい
- 実際の開発チームのメンバーのように聞こえたい

## License

このプロジェクトは MIT License で公開されています。

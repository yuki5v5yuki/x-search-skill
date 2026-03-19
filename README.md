# x-search - Claude Code Skill

X（旧Twitter）でリアルタイム検索を行い、最新の投稿を日本語で要約する Claude Code スキルです。

## 概要

Playwright MCP サーバーを使って X.com にアクセスし、キーワード検索を実行。検索結果のスクリーンショットを取得して、投稿内容を日本語で要約します。

## 必要な環境

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)
- [Playwright MCP Server](https://github.com/anthropics/mcp-playwright) が設定済みであること
- X（Twitter）にログイン済みのブラウザセッション

## インストール

`SKILL.md` を Claude Code のスキルディレクトリにコピーしてください：

```bash
# スキルディレクトリを作成（なければ）
mkdir -p ~/.claude/skills/x-search

# SKILL.md をコピー
cp SKILL.md ~/.claude/skills/x-search/SKILL.md
```

## 使い方

Claude Code で以下のように話しかけるとスキルが発動します：

- 「Xで○○を検索して」
- 「twitterで○○について調べて」
- 「SNSでの評判を調べて」
- 「Xで○○についてどう言ってる？」

## トリガーワード

X、Twitter、ツイッター、SNS検索に関するリクエスト全般で発動します。

## ライセンス

MIT

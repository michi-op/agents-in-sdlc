---
title: "レッスン 12 - GitHub Pages でサイトを公開する"
description: "GitHub Copilot アプリで Pages のワークフローを設定し、プルリクエストを確認して、公開された Space Quiz を検証します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pages を使って Space Quiz を公開します。Copilot がワークフローの準備と公開手順を案内しますが、変更の確認とサイトが公開されていることの検証はユーザーの責任です。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages のデプロイ設定を依頼します。
- ワークフローとプルリクエストをマージ前にレビューします。
- デプロイ状況を確認し、公開されたサイトを検証します。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、利用者が簡単に試せる公開 URL が必要です。GitHub Pages を使えば、サーバーやランタイム依存関係を追加せずに、静的なサイトを公開できます。

## Copilot にデプロイを準備させる

> [!WARNING]
> プルリクエストを作成すると、コードをコミットしてプッシュする場合があります。承認設定と宛先リポジトリを確認してから、次のプロンプトを送信してください。

Copilot app の `space-quiz` セッションで次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストを確認する

1. リポジトリに README がない場合だけ、README が追加されることを確認します。
2. ワークフローのビルド、デプロイ手順、トリガー、権限を含むプルリクエストの変更を確認します。
3. ワークフローが未マージのプルリクエストではなく、デフォルトブランチからデプロイすることを確認します。
4. 修正を依頼し、更新された差分を確認します。マージを承認する前に、必要なプルリクエストチェックが完了するまで待ちます。

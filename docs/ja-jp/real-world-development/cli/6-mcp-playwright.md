---
title: "レッスン 6 - Playwright MCP で機能を検証する"
description: "Copilot CLI の Playwright MCP を確認または設定し、ブラウザーでフィルタリング機能を操作します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

データや外部サービスだけでなく、自動化ツールを Copilot に使わせる必要がある場合があります。これは MCP サーバーが担う領域です。MCP サーバーを使うと、Copilot CLI は組み込み機能を超えてツールやサービスへアクセスできます。

このレッスンでは、次の作業を行います。

- Model Context Protocol (MCP) と Copilot CLI の利用方法を理解します。
- 利用可能でない場合は Playwright MCP サーバーを追加します。
- エージェントにブラウザーを操作させてフィルタリング機能を確認します。

## シナリオ

ユニットテストや end-to-end テストは重要ですが、UI の更新を検証するには実際に UI を操作する必要があります。Copilot が利用者と同じように Web サイトを操作できるようにし、更新が想定どおりに動作するかの確信を高めます。

## Model Context Protocol (MCP) とは

[Model Context Protocol (MCP)][mcp-blog-post] は、AI エージェントが外部ツールやサービスと通信するための方法です。MCP により、AI エージェントはリアルタイムで外部ツールやサービスにアクセスし、作業を代行できます。

[mcp-blog-post]: https://github.blog/news-insights/product-news/introducing-the-model-context-protocol/

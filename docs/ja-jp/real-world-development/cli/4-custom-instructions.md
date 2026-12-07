---
title: "レッスン 4 - カスタム指示で Copilot を誘導する"
description: "リポジトリの instruction ファイルを確認し、ドキュメント基準を追加してフィルタリングコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使った作業では、コンテキストが重要です。[Instruction ファイル][instruction-files]には、必要なコードだけでなく、コードをどのような構成にするかも記述できます。フィルタリングを実装したら、Copilot が使う instruction を確認し、ドキュメント基準を追加してコードに適用します。

このレッスンでは、次の作業を行います。

- リポジトリで使われている instruction ファイルを確認します。
- ドキュメントの基準を追加します。
- 新しい基準をフィルタリングコードに適用します。

## シナリオ

チームでは、実装だけでなくドキュメントの一貫性も重視しています。Copilot に既存の規約を読み込ませ、新しいドキュメント基準を instruction ファイルとして保存し、その基準に従って変更を進めます。

[instruction-files]: https://docs.github.com/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot

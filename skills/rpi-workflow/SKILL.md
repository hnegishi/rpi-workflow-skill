---
name: rpi-workflow
description: research・plan・implement を一連で進める統合スキル。調査と計画を成果物として残し、合意後に実装する。
allowed-tools: Read, Edit, Write, Grep, Glob, Task
---

# RPI Workflow

## 目的

- 調査→計画→実装を一貫した流れで進める
- 合意と根拠が残る形で変更を実行する

## ドキュメントディレクトリ

- 成果物は `.rpi-workflow-doc/yyyy-mm-dd-{タスク名}/` に配置する
- このディレクトリに以下を作成する
  - `research.md` — 調査メモ
  - `plan.md` — 計画メモ

## 方針

- 事実と推測を分ける
- 合意前に実装しない
- 計画に沿わない変更は行わない
- 変更影響は最小限にする

## ワークフロー

1. Research
2. Plan
3. Annotation
4. Implement
5. Feedback Loop
6. Done

## Research

- [reference/research.md](reference/research.md) に従って調査を実行する

## Plan

- [reference/plan.md](reference/plan.md) に従って計画を作成する

## Annotation

- `plan.md` のレビューをユーザーに依頼する
- 注釈や懸念を `plan.md` に反映する
- 合意が得られるまで実装を開始しない

## Implement

- [reference/implement.md](reference/implement.md) に従って実装を実行する

## Feedback Loop

- 実装結果を共有し、ユーザーのレビュー/テストを待つ
- 正しくない場合は「短い修正指示」を受け取り、Implement を再実行する
- 正しい場合は「追加タスクがあるか」を確認する
- 追加タスクがあれば Implement に戻る
- 追加タスクがなければ完了として終了する

## Done

- 変更内容とテスト結果を簡潔に報告する
- 方向転換が必要なら Plan に戻って再合意する

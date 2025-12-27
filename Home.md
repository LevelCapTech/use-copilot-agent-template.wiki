---
title: Copilot Agent 運用ベストプラクティス（仕様一元管理 + 設計→実装ループ + CI品質ゲート）
tags:
  - GitHub
  - Copilot
  - Agent
  - BestPractice
---

# Copilot Agent 運用ベストプラクティス
このドキュメントは、GitHub Copilot coding agent を前提に、**仕様の単一情報源（SSOT）**を整備し、  
**設計→実装の2段階ループ**と**CI品質ゲート**で、出力品質の再現性を最大化するための運用規約である。

---

## 目的
- Copilot や自動エージェントが参照する仕様の散在を解消する
- 仕様逸脱・手戻り・レビューばらつきを最小化する
- 「人が頑張る」ではなく **CI を唯一の品質判定（Done定義）**にする

---

## 前提（公式仕様の要点）
- Copilot coding agent は **リポジトリ単位のカスタム指示**を参照できる
  - `/.github/copilot-instructions.md`（リポジトリ全体）
  - `/.github/instructions/**/*.instructions.md`（複数 / パス適用）
- Issue を Copilot にアサインした後に追記した Issue コメントは **認識されない**  
  → 追加情報は **PR へのコメント**で渡す必要がある

---

## 全体設計（3本柱）
1. **二層構造**
   - 規範層（短く強いルール）: `.github/copilot-instructions.md`
   - 仕様層（SSOT）: `.github/copilot/*.md`
2. **2段階ループ**
   - Phase A: 設計固定（implementation plan）
   - Phase B: 実装→CIゲート通過
3. **CI品質ゲート**
   - lint / format / typecheck / test / security を必須化し、失敗時はマージ不可

---

## ディレクトリ構成（推奨）
```plaintext
.github/
├── copilot-instructions.md                # 規範層（短く強い。全タスク共通）
├── instructions/                          # 実行指示レイヤ（自動適用。複数OK）
│   ├── python.instructions.md
│   ├── tests.instructions.md
│   ├── workflows.instructions.md
│   └── docs.instructions.md
└── copilot/                               # 仕様層（SSOT。参照の単一情報源）
    ├── 00-index.md                        # 入口/参照順/リンク集
    ├── 10-requirements.md                 # 要件（機能/非機能/受入条件/スコープ外）
    ├── 20-architecture.md                 # 設計（責務/依存/データフロー/Mermaid）
    ├── 30-coding-standards.md             # コード規約（命名/例外/ログ/型/依存）
    ├── 40-testing-strategy.md             # テスト戦略（種別/モック/重要パス）
    ├── 50-security.md                     # セキュリティ（脅威/入力検証/Secrets）
    ├── 60-ci-quality-gates.md             # CIゲート（必須ジョブ/コマンド/基準）
    ├── 70-adr/                            # ADR（設計判断の履歴）
    │   └── ADR-0001-template.md
    └── 80-templates/                      # 作業テンプレ（計画/PR/レビュー）
        ├── implementation-plan.md
        ├── pr-checklist.md
        └── code-review-checklist.md
```

## ファイルごとの役割

### 1) `.github/copilot-instructions.md`（規範層）
**短く強い**ことを最優先。必須項目:
- 出力規格（完全実装、擬似コード禁止、DocはMarkdown）
- 設計→実装の順序固定（設計なしで書き始めない）
- 例外処理・型・コメント・テスト必須
- セキュリティ（Secrets/PII のコード・ログ出力禁止）
- Done定義（CI緑、テスト追加、Doc更新）

### 2) `.github/instructions/**/*.instructions.md`（実行指示レイヤ）
**自動適用される実務ルール**を書く。`applyTo`（glob）で対象を限定し、ルールを具体化する。

例:
- `python.instructions.md`: 型/例外/構造化ログ/必須コマンド
- `tests.instructions.md`: テスト命名/フィクスチャ/モック方針
- `workflows.instructions.md`: 最小権限/キャッシュ/Secrets取り扱い
- `docs.instructions.md`: Markdown/mermaidルール

### 3) `.github/copilot/*.md`（仕様層 = SSOT）
- 仕様・設計判断・品質基準の**単一情報源**
- 変更はここに集約（重複させない）
- `00-index.md` に参照順（優先度）を明記し、迷いを排除

---

## 開発フロー（2段階ループ）

### Phase A: 設計固定（Design PR）
- Copilot は実装前に **implementation-plan** を作る
- 成果物: `80-templates/implementation-plan.md` 形式の設計ドキュメント
- 原則: **コード変更は禁止**（ドキュメントのみのPR）

設計に必須の要素:
- 変更ファイル一覧（新規/修正）
- 責務/依存整理（Mermaid 1枚）
- 例外系/境界条件
- 受入条件→テストへの落とし込み方針

### Phase B: 実装→CIゲート通過（Implementation PR）
- plan を前提に実装
- テスト追加（受入条件をテストで担保）
- CI 品質ゲート（lint/test/security 等）を全通過するまで修正

---

## Mermaid（フロー図）

```mermaid
flowchart TD
  A["Copilot Agent"] --> B["設計出力 (implementation-plan.md)"]
  B --> C["人間レビュー（設計）"]
  C --> D["実装"]
  D --> E["CI品質ゲート (lint/test/security)"]
  E -->|Pass| F["PRマージ"]
  E -->|Fail| G["修正・再実行"]
```

## Issue 運用（重要ルール）

### ルール1: **Copilot アサイン前に Issue 本文へ要件を全部入れる**
- アサイン後に追記した Issue コメントは Copilot に渡らない
- 追加情報は **PR コメント**で渡す

### ルール2: 設計依頼 Issue と 実装依頼 Issue を分離する
- 設計 Issue: 設計PR（ドキュメントのみ）
- 実装 Issue: 確定 plan のパスを固定し、その範囲でのみ実装

---

## Issue テンプレ

### A) 設計依頼（Design）
**タイトル:** `[DESIGN] <目的>`

**本文:**
- ゴール（1〜3行）
- 成果物（必須）: implementation-plan の作成/更新（コード変更禁止）
- 参照必読:
  - `.github/copilot-instructions.md`
  - `.github/copilot/00-index.md`
  - `.github/copilot/10-requirements.md`
  - `.github/copilot/20-architecture.md`
  - `.github/copilot/60-ci_quality-gates.md`
- 制約:
  - 互換性（破壊的変更禁止）
  - Secrets/PII の扱い
- Done:
  - plan がテンプレ必須項目を満たし、人間レビューで承認可能

### B) 実装依頼（Implement）
**タイトル:** `[IMPLEMENT] <目的>`

**本文:**
- ゴール: plan 通りに実装し、CIゲートを全通過する
- 入力（設計の場所）:
  - `path/to/implementation-plan.md`（確定 plan）
  - plan 以外の仕様変更禁止（必要なら設計 Issue に戻す）
- 参照必読:
  - `.github/copilot-instructions.md`
  - `.github/instructions/**/*.instructions.md`
  - `.github/copilot/30-coding-standards.md`
  - `.github/copilot/40-testing-strategy.md`
  - `.github/copilot/50-security.md`
  - `.github/copilot/60-ci-quality-gates.md`
- Done:
  - lint/test/security が全て Pass
  - PR本文に「受入条件の検証結果」「変更点要約」「リスク/ロールバック」を記載

---

## CI品質ゲート（最小要件）
- 必須ジョブ（例）:
  - format
  - lint
  - typecheck
  - test
  - security scan（依存脆弱性 / SAST など最低限）
- ブランチ保護:
  - required status checks を設定し、失敗時はマージ不可
- 実行コマンドは固定（例: `make fmt`, `make lint`, `make test`, `make ci`）

---

## ADR 運用
- 重要な設計判断（採用/却下理由、代替案、影響範囲）は ADR に残す
- 命名例:
  - `ADR-YYYYMMDD-<title>.md` または `ADR-0001-<title>.md`
- 目的:
  - 後続タスクで Copilot が判断根拠を参照できるようにする（設計の再現性向上）

---

## リスクと対策

| リスク | 影響 | 対策 |
|---|---|---|
| 各mdの重複・不整合 | 仕様の信頼性低下 | `00-index.md` に参照順と責務分担を明記 |
| CI未整備 | 品質ゲート不成立 | `60-ci-quality-gates.md` に必須ジョブ/コマンドを固定 |
| Issueが曖昧 | Copilotの出力が不安定 | 設計Issue/実装Issueを分離し、planパスを固定 |

---

## 完成度ゲート（この状態を達成したら運用開始）
- `copilot-instructions.md` が短く強い形で確定し、実務ルールが instructions/ に分割されている
- `10-60` の仕様が最小構成で埋まり、テンプレが運用されている
- 設計PR→実装PR のループが回り、CI が唯一の品質判定として機能している
- ADR が増えるほど、実装時の迷いが減っている

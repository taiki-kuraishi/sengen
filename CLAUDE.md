# sengen

宣言してから殴り合うジャンケン。設計は `docs/specs/2026-08-26-sengen-design.md` が唯一の
source of truth で、実装で迷ったら**まずそこを読む**。

## ドキュメントの扱い

| 置き場所                  | git             | 何                                              |
| ------------------------- | --------------- | ----------------------------------------------- |
| `docs/specs/`             | **commit する** | 設計。何を作るか、なぜそう決めたか              |
| `docs/superpowers/plans/` | **commit しない** | 実装計画。どう作るか                          |

**実装計画を commit / push しないこと。** `.gitignore` で `docs/superpowers/` ごと外して
あるが、`git add -f` などで押し込まないこと。計画は作業中の足場であって、リポジトリの
成果物ではない — 実装が終われば git 履歴と spec が記録になり、計画は嘘になる。

spec は逆に必ず commit する。実装より spec が先に動くこともあり、そのときは spec の変更を
単独の commit にして「なぜ変わったか」を残す。

## 規約

- commit メッセージは gitmoji + 英語 1 行: `<gitmoji> <type>[(<scope>)]: <message>`。
  本文は書かない (`Co-Authored-By:` トレーラーは可)。`--no-verify` は使わない
- PR 本文は `.github/pull_request_template.md` の構成に従う
- パッケージ管理は bun。ただし workspace ではなく単一 `package.json`。依存は
  `"catalog:"` を使わずバージョンを直書きする

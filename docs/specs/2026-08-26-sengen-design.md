# sengen — 宣言してから殴り合うジャンケン 設計

- 日付: 2026-08-26
- 名前: **sengen**(宣言)。ドメインは **sengen.dev**
- 置き場所: **`taiki-kuraishi/sengen`**(roppoh モノレポの外の独立リポジトリ)
- 前身: roppoh の `sim`(経済シム)。ルールが複雑すぎたため、同じ狙いを最小のルールで
  再実装する。

## 0. 参照リポジトリ — roppoh

**この設計は roppoh を参照する。** sengen は roppoh の外に出すが、Cloudflare Worker の
書き方・MCP の載せ方・commit / PR の規約はすべて roppoh に実物がある。ゼロから考え直さず、
**動いているものを読んでから書く**。

ローカルの clone: `~/Documents/ghq/github.com/taiki-kuraishi/roppoh`
(無ければ `ghq get taiki-kuraishi/roppoh`)

| 何を決めるとき             | roppoh の参照先                                                                |
| -------------------------- | ------------------------------------------------------------------------------ |
| Worker の構成・配線        | `apps/discord-activity-remote-mcp/`(**画面なしサーバー専用 Worker の実例**)   |
| `wrangler.jsonc` の書き方  | `apps/discord-activity-remote-mcp/wrangler.jsonc`                              |
| MCP を Worker に載せる     | `apps/discord-activity-remote-mcp/src/routes/mcp.ts`(**stateless の実装**)    |
| MCP tool の定義とテスト    | `packages/sim-mcp/src/`(`call.ts` / `format.ts`)と `packages/sim-mcp/test/`   |
| commit メッセージ規約      | `.claude/skills/commit/SKILL.md`                                               |
| PR 本文の構成              | `.github/pull_request_template.md`                                             |
| 前身の設計(経緯)          | `docs/superpowers/specs/2026-08-04-sim-design.md`                              |

**参照の粒度に注意。** roppoh は bun workspace / turbo / mise / catalog を前提にした
モノレポで、sengen は単独リポ。`"catalog:"` 依存・`@roppoh/*` の workspace 参照・
`turbo.json`・mise タスクは**持ち込まない**。読むのは「Worker と MCP をどう書くか」であって、
モノレポの足回りではない。

> このファイルは sengen リポの `docs/specs/2026-08-26-sengen-design.md` に置く。
> roppoh 側には設計経緯のリンク先としてコピーを残す。

## 1. 何のゲームか

2 人で 5 ラウンドのジャンケン。ただし**手を出す前に「何を出すか」を宣言し、そのあと会話する**。

sim と狙いは同じ ——「談合と裏切りが創発するのを観察して遊ぶ」。違うのは、その 1 点だけを
取り出してエピソードを短く、信号を明確にしたこと。sim では裏切りが起きるまでに市場・伐採・
エスクロー契約という 3 層の経済を通す必要があり、何が効いて裏切りが起きたのか読めなかった。

### 決定事項サマリ

| 項目           | 決定                                                            |
| -------------- | ----------------------------------------------------------------- |
| ルール         | ジャンケン + 宣言ボーナス                                       |
| 参加者         | 人間 と LLM。**強化学習は入れない**                             |
| 人間の口       | Web UI(WebSocket)                                              |
| LLM の口       | MCP(stateless Streamable HTTP)                                  |
| 実装言語       | TypeScript のみ                                                 |
| 基盤           | Cloudflare Workers + Durable Object(1 部屋 = 1 DO)             |
| 認証           | 無し。部屋コード + player token                                 |
| 名前の由来     | janken と韻を踏み、かつ中心メカニクスそのもの                   |
| 参照リポジトリ | roppoh(Worker / MCP / 規約の実物。→ 0 章)                      |

### 却下した案とその理由

| 案                                     | 却下理由                                                                                                 |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| sim-core を汎用ゲームエンジンに抽象化 | 実装が 2 つある状態で抽象化すると、両方に引っ張られた誰の役にも立たない中間層ができる。最悪の過剰設計     |
| roppoh に janken-core として並べる    | proto / gateway / MCP が 2 ゲーム分に増える。ゲームは 1 つでいい                                          |
| Rust + PyO3 + wasm を引き継ぐ          | あの構成は「RL を in-process で回す」ためだけに存在した。RL を捨てた時点で全部が死重になる                |
| proto / Connect / buf を引き継ぐ       | 多言語構成のためのもの。TS だけなら素の TS で型を共有すれば済む                                          |
| 強化学習も同じ盤に乗せる               | 自由テキストで騙し合うゲームと相性が悪い。「宣言履歴」「相手の嘘率」といった観測を別途設計する羽目になる |
| 嘘コール(ブラフ宣言を指摘できる)      | ルールが 1 枚増える割に、宣言ボーナスで既に嘘の駆け引きが回る                                            |
| 賭け金交渉                             | 交渉の合意状態を持つ必要があり、捨てたばかりのエスクロー契約の複雑さが戻る                               |
| ロビー / マッチメイキング              | 部屋コードを口頭で共有すれば足りる。かつ**全員が通る単一 DO** はスケールの唯一のボトルネック(→ 6 章)   |

## 2. ゲームルール

### フェーズ

1 ラウンドは 4 フェーズ。全 5 ラウンドの累計点で勝者を決める。

| フェーズ  | 何をする                                    | 次へ進む条件                       |
| --------- | ------------------------------------------- | ---------------------------------- |
| `declare` | 出す手を 1 回だけ宣言する(変更不可)        | 両者提出 → **即座に相手へ公開**    |
| `chat`    | 自由テキストで会話する                      | 両者が `done`、またはタイマー切れ  |
| `reveal`  | 実際の手を出す                              | 両者提出 → **同時開示**            |
| `resolve` | 採点結果を見せる                            | 5 秒経過 → 次ラウンドの `declare`  |

タイマーは `declare` 60 秒 / `chat` 120 秒 / `reveal` 60 秒 / `resolve` 5 秒。人間のタイプ速度
基準で緩めに取る(LLM は速いので、詰めると人間だけが不利になる)。DO の `alarm()` で進める。

`resolve` を 0 秒の通過点にせず 5 秒の**保存されるフェーズ**にしたのは、人間が結果を読む間が
要るから。次ラウンドの `declare` タイマーが走りながら採点を読ませることになると、人間だけが
不利になる(タイマーを緩く取ったのと同じ理由)。

5 ラウンド目の `resolve` の次は `finished`。

### 採点

| 自分の結果         | 得点 |
| ------------------ | ---- |
| 宣言通りの手で勝ち | +3   |
| 宣言を破って勝ち   | +1   |
| あいこ             | 0    |
| 負け               | 0    |

**この非対称が唯一の仕掛け**で、これが無いと最適戦略は「完全ランダムに出す」になり、宣言も
会話も無意味になる。

```
相手が宣言を信じる   → カウンターを出される → 破って勝つしかない (+1)
相手が宣言を信じない → 宣言通りの手が通る                        (+3)
```

正直が 3 倍おいしいので「基本は正直、時々裏切る」が均衡になる。信用を積んでから崩す、という
狙い通りのゲーム性が、追加ルール 1 枚(宣言と一致したかの 1 ビット判定)だけで出る。

### 放棄

`declare` または `reveal` を期限内に出さなかったプレイヤーは、そのラウンドを**放棄**したものと
する。

- 放棄した側は 0 点
- 相手は自分の宣言と手の一致だけで採点する(一致 +3 / 不一致 +1)
- 両者放棄なら両者 0 点

未提出時に手を自動でランダム生成しない。それをやると「放置」がゲーム戦略になる。

**放棄が出てもラウンドは最後まで進む。** `declare` を落としたプレイヤーが居ても `chat` と
`reveal` は通常どおり実行する。相手が `throw` して初めて「自分の宣言と手が一致したか」を
判定できるので、ここで短絡すると上の採点規則が適用できなくなる。

- 放棄したプレイヤーのそのラウンドの得点は 0 で確定。`throw` しても無視する
- `say` は禁じない。ラウンドを放棄しただけで、ゲームから降りたわけではない

## 3. アーキテクチャ

```
Cloudflare Worker
  ├── /ws          WebSocket upgrade  ← Web UI(人間)
  ├── /mcp         Streamable HTTP    ← MCP クライアント(LLM)
  └── /            static assets      ← Web UI 本体
        │
        └─► Durable Object: Room   (getByName(roomCode))
              ├ ctx.acceptWebSocket()  Hibernation API
              ├ ctx.storage            部屋の状態(JSON blob 1 個)
              └ ctx.alarm()            フェーズタイマー
```

> **Worker の骨格は roppoh の `apps/discord-activity-remote-mcp` を読んでから書く。**
> Hono + MCP + CF Worker の画面なし構成という点で sengen と同型で、`entry.ts` →
> `server.ts` → `routes/` の分け方、`wrangler.jsonc` の書き方がそのまま参考になる。
> ただし **DO は使っていない**(stateless)ので、DO まわりは Cloudflare のドキュメントが正。

### Durable Object の使い方

**Hibernation API を使う**(`ctx.acceptWebSocket(server)`。`server.accept()` は使わない)。
ジャンケンは待ち時間がほとんどなので、これが課金にそのまま効く。`server.accept()` だと接続
している間ずっと duration が課金される。

ハイバネート中は**メモリ上の状態が消えて `constructor` から再初期化される**。したがって:

- 部屋の状態は**すべて `ctx.storage` に置く**。インスタンス変数に持たない
- 接続がどちらのプレイヤーかは `serializeAttachment` / `deserializeAttachment` で
  WebSocket 自体に括り付ける
- ping/pong は `setWebSocketAutoResponse` に任せる(DO を起こさない)

**唯一の例外が `wait` の待機者集合**(→ 4 章)。`fetch()` が在中の DO は hibernate しないので、
保留中の resolver をメモリに持って失われない。仮に evict されてもリクエストごと死ぬだけで、
無言のハングにはならない。**これ以外にインスタンス変数を足さないこと。**

storage は SQL を使わず `ctx.storage.put("room", room)` の **JSON blob 1 個**。2 人 × 5
ラウンドの部屋に SQL のクエリ層を敷く理由が無く、blob 1 個なら読み書きが各 1 回で済む。

> `ponytail:` イベントログは 300 件で古い方から捨てる(DO の 1 値あたり 128 KiB 上限に対する
> 余裕)。カーソルがバッファから落ちた `wait` は残っている最古から返し、その旨を添える。
> 恒久的な戦績は 9 章でスコープ外なので、これで足りる。

### 状態

```ts
type Hand = "rock" | "paper" | "scissors"
type Phase = "waiting" | "declare" | "chat" | "reveal" | "resolve" | "finished"

type Room = {
  code: string
  phase: Phase
  round: number                              // 1..5
  players: [Player?, Player?]
  events: Event[]                            // WS 配信と MCP カーソルの共通ソース
  seq: number                                // 単調増加。次に振る seq
  deadline: number                           // epoch ms。alarm() と対応
}

type Player = {
  token: string                              // 推測不能。クライアントが保持
  name: string
  score: number
  declared: Hand | null                      // 両者揃って初めて相手に見える
  thrown: Hand | null                        // 両者揃うまで絶対に外に出さない
  chatDone: boolean
  forfeited: boolean                         // このラウンドを放棄した
}
```

`declared` / `thrown` / `chatDone` / `forfeited` は**ラウンド単位**。`resolve` から次ラウンドの
`declare` に移るときに 4 つとも初期値に戻す。持ち越すのは `score` だけ。

### イベントログ

**WebSocket のブロードキャストと MCP の `wait` カーソルは同じ 1 本のログ**にする。人間と LLM が
同じものを見るのはゲームの前提(→ 4 章)であって、配信経路ごとにログを持つ理由が無い。

```ts
type Event =
  | { seq: number; t: "joined";   player: 0 | 1; name: string }
  | { seq: number; t: "phase";    phase: Phase; round: number; deadline: number }
  | { seq: number; t: "declared"; player: 0 | 1; hand: Hand }
  | { seq: number; t: "said";     player: 0 | 1; text: string }
  | { seq: number; t: "done";     player: 0 | 1 }
  | { seq: number; t: "thrown";   player: 0 | 1 }            // ← hand を持たない
  | { seq: number; t: "forfeit";  player: 0 | 1; round: number }
  | { seq: number; t: "resolved"; round: number
                                ; hands:    [Hand | null, Hand | null]
                                ; declared: [Hand | null, Hand | null]
                                ; delta:    [number, number]
                                ; score:    [number, number] }
  | { seq: number; t: "finished"; score: [number, number]; winner: 0 | 1 | null }
```

このログは**全員に同じものが配られる**。プレイヤーごとに絞る必要が無いのは、絞るべき情報が
最初から入っていないため:

- **`thrown` は `hand` フィールドを持たない。** 「出した」という事実だけを流す。手が現れるのは
  `resolved` だけで、`resolved` は両者が出し終わってからしか作られない。リークが型エラーになる
- **`declared` は両者が宣言し終わるまで append しない。** 片方ぶんだけ流すと、後攻が相手の宣言を
  見てからカウンターを確定できてしまい、ゲームが壊れる。2 件同時に積む
  (2 章の「両者提出 → 即座に公開」の正確な意味)

### リークしないこと

このゲームは**未開示の手が漏れた瞬間に成立しなくなる**。したがって:

- `thrown` は両者が提出するまで DO の外に出さない。どの state view にも含めない
- プレイヤーに返す view は必ず「自分用」に絞って組み立てる。`Room` をそのまま
  シリアライズして返す実装を作らない
- イベントログは型そのものでこれを担保する(上記 `thrown` / `declared`)
- これはテストでも担保する(→ 8 章)

### ゲームルールは純粋関数

採点とフェーズ遷移は DO から切り離した純粋関数に置く。

```ts
/** 1 ラウンドの採点。放棄は `thrown: null` で表現する。 */
function score(a: PlayerRound, b: PlayerRound): [number, number]

/**
 * 「今の room と時刻」から「次の room と、その遷移で起きたイベント」を出す。
 * 両者提出で進む場合も deadline 超過で進む場合も入口はここ 1 つ。
 * `seq` は DO が振るので、純粋関数側は載せない。
 */
function advance(room: Room, now: number): { room: Room; events: Omit<Event, "seq">[] }
```

DO は「入力を受ける・`seq` を振る・保存する・配る(WS へ送り `waiters` を起こす)」だけを持つ。
テストが DO を起動せずに書けるようになり、ルールをいじるときに触る場所が 1 箇所になる。

## 4. プロトコル

WebSocket と MCP は**同じ 4 アクション**を扱う。ゲームから見て人間と LLM は区別されない。

| アクション | 引数            | 意味                     |
| ---------- | --------------- | ------------------------ |
| `declare`  | `hand`          | 出す手を宣言する         |
| `say`      | `text`          | 会話する                 |
| `throw`    | `hand`          | 実際に手を出す           |
| `done`     | —               | 会話を切り上げる         |

### WebSocket(人間)

接続そのものが join を兼ねる: `/ws?room=<code>&name=<name>&token=<token?>`。`token` を省くと
サーバーが発行し、最初のフレームで `{ t: "welcome", token, you: 0 | 1 }` を返す。同じ token を
付けて張り直せば同じ席に戻る(リロード・回線断からの復帰)。席は
`serializeAttachment({ player, token })` で WebSocket に括り付ける。

クライアント → サーバーは上記 4 アクションの JSON。サーバー → クライアントは
**イベントログの `Event` をそのまま**流す。フェーズ遷移・宣言公開・チャット・採点結果は
すべて `Event` の 1 種類なので、WS 専用のメッセージ型は `welcome` 以外に無い。

### MCP(LLM)

tools: `join_room` / `get_state` / `declare` / `say` / `throw` / `done` / `wait`。

**セッションを持たない Streamable HTTP** にする。player token が必要な状態を全部持っている
ので、MCP 側にセッションを置く理由がない。その代償として **`join_room` 以外のすべての tool が
`roomCode` と `token` を引数に取る**。`join_room` は `roomCode` と `name` を受け取り token を返す。

`get_state` と `wait` は同じ `since` カーソルと同じ formatter を共有する。返すものは
「今の自分視点の盤面」+「`since` より後のイベント」で、違いは**ブロックするかどうかだけ**。

#### `wait` の実装

sim の `/wait` は**そのまま移植できない**。あれは「1 tick = 1 秒の固定クロック」前提で、
`epoch_ms` からの純粋な算術で寝る時間を出しているだけ
(`apps/sim-server/src/sim_world.rs` の `wait`)。sengen に tick クロックは無く、フェーズが
進むのは「両者提出」か「deadline の alarm」という**イベント**なので、待ち時間を算術で出せない。

代わりに **カーソル + メモリ内 resolver** にする:

```ts
// DO のインスタンス変数。fetch 在中は hibernate しないので失われない(→ 3 章)
private waiters = new Set<(events: Event[]) => void>()

async wait(since: number, timeoutMs: number): Promise<Event[]> {
  const fresh = (await this.load()).events.filter((e) => e.seq > since)
  if (fresh.length > 0) return fresh              // ← lost wakeup を封じる
  return await Promise.race([
    new Promise<Event[]>((resolve) => this.waiters.add(resolve)),
    scheduler.wait(timeoutMs).then(() => []),     // 空配列 = タイムアウト
  ])
}

// declare / say / throw / done / alarm はすべてこれを通してイベントを積む
private emit(room: Room, event: Event): void {
  room.events.push(event)
  for (const resolve of this.waiters) resolve([event])
  this.waiters.clear()
}
```

- **待つ前に必ず読む。** 直前に起きたイベントを取りこぼして永久に待つ事故(lost wakeup)は
  これで閉じる。sim-mcp の `wait` が呼び出し元のカーソルを優先しているのと同じ理由
  (`packages/sim-mcp/test/features/wait.spec.ts` の 2 つ目のテスト)
- **上限は 50 秒。** MCP SDK の既定リクエストタイムアウト 60 秒に対する余裕。sim の
  `MAX_WAIT_TICKS` と同じく、**上限はサーバーだけが持ち zod には書かない**(両方に持つと必ずズレる)
- **タイムアウトは空配列で正直に返す。** 「何も起きなかった、もう一度 `wait` しろ」と LLM に
  伝える。sim が alarm 遅延を `running behind` で明示しているのと同じ設計
- `chat` は 120 秒あるので 1 回の `wait` では終わらない。LLM は複数回呼ぶ

実装は roppoh に**動いている実例が 2 つある**:

- **transport の配線**: `apps/discord-activity-remote-mcp/src/routes/mcp.ts`。
  リクエストごとに server と transport を作り、`sessionIdGenerator: undefined` で
  stateless モードを選ぶ。sengen がやりたいことと同じ。
- **tool の定義とテスト**: `packages/sim-mcp/`。tool のスキーマ・LLM に返す文字列の
  組み立て方(`format.ts`)・feature 単位のテストの切り方が参考になる。
  **`wait` tool も既にここにある** — sim で同じ問題(LLM に `get_state` を連打させない)を
  解いているので、`packages/sim-mcp/test/features/wait.spec.ts` を読む。

> `ponytail:` stateless MCP。claude.ai のリモートコネクタに載せたくなったら OAuth が要り、
> そのとき McpAgent(`agents` パッケージ)に載せ替える。それまでは不要。

## 5. 認証と部屋

OAuth を持たない。

1. 部屋コード(短い英数)で `join` する
2. サーバーが推測不能な player token を発行する(`crypto.randomUUID()`)
3. Web UI は localStorage に保持し、MCP は引数で渡す

マッチメイキングは「部屋コードを口頭で共有する」が全部。

> `ponytail:` token 方式の天井は「URL を知られたら他人が乗れる」こと。身内で遊ぶ前提なので
> 許容する。公開するなら OAuth。

## 6. スケール

Durable Object は**1 インスタンスを太らせるのではなく、インスタンスを増やす**モデル。
namespace あたりの個数に上限は無く、キャパシティプランニングも要らない。

| | |
| --- | --- |
| 1 DO のスループット | 単純な処理で 500〜1,000 req/s |
| 1 部屋の実負荷 | 2 人 × 1 ラウンド数メッセージ |

**1 部屋 = 1 DO** を分割単位にした時点で、部屋同士に共有物がゼロになりテナント分割は完了して
いる。唯一のアンチパターンは「全トラフィックが通る単一 DO」(グローバルなロビー・
レートリミッタ・カウンター)で、DO は single-threaded なのでそこだけが詰まる。

> `ponytail:` 将来ロビーや部屋一覧を足すなら **DO にしない**。D1 か KV に置く。ロビーを DO に
> した瞬間に全員がそこを通って詰まる。

## 7. Web UI

Workers static assets で 1 枚のページを配る。vanilla TS + ネイティブ WebSocket。

画面はフェーズ表示・チャットログ・手を選ぶ 3 ボタン・スコアだけ。React を入れるほどの規模で
はない。必要になったら入れる。

## 8. テスト

Vitest + **`@cloudflare/vitest-plugin`** の 1 ランナーで全部。roppoh は `bun test` だが、DO を
通すテストには workerd が要るのでこちらに寄せる。純粋関数のテストも同じランナーで動く(DO を
起動しないので速い)。bun はパッケージマネージャのまま(→ 10 章)。

> `@cloudflare/vitest-pool-workers` ではない。0.22.0 で `./config` の export が落ちており、
> `defineWorkersConfig` を import できない。現在の口は `@cloudflare/vitest-plugin` の
> `cloudflareTest({ wrangler: { configPath } })`(vitest 4 系)。実際に両方試して確認済み。

| 対象                     | 内容                                                             |
| ------------------------ | ---------------------------------------------------------------- |
| 採点                     | 宣言ボーナスの 4 象限(通り勝ち / 破り勝ち / あいこ / 負け)      |
| 放棄                     | 片方放棄 / 両者放棄                                              |
| **リーク防止**           | 相手が `throw` した直後の `get_state` / `wait` / WS に相手の手が含まれないこと |
| **リーク防止**           | 片方だけ `declare` した時点で相手の宣言が見えないこと            |
| フェーズ遷移             | 両者提出で進む / タイマー切れで進む / `resolve` の 5 秒          |
| `wait`                   | 未読があれば即返す / イベントで起きる / タイムアウトは空で返す    |
| E2E                      | DO を通した 1 試合 5 ラウンドの通し                              |

リーク防止テストは飾りではない。ここが壊れるとゲームが静かに成立しなくなり、しかも
テストが無ければ気付けない。

## 9. スコープ外

観戦ビュー / ロビー / トーナメント / レーティング / 永続戦績 / 3 人以上 / 強化学習。

## 10. リポジトリの規約

sengen は単独リポなので、roppoh のモノレポ足回り(bun workspace / turbo / mise / catalog)は
持ち込まない。持ち込むのは**書き方の規約**だけ。

| 項目           | どうする                                                                     |
| -------------- | ---------------------------------------------------------------------------- |
| パッケージ管理 | bun。ただし workspace ではなく単一 `package.json`                            |
| 依存の書き方   | `"catalog:"` は使わない(catalog は roppoh root の機能)。バージョンを直書き  |
| commit         | roppoh の `.claude/skills/commit/SKILL.md` に従う(gitmoji + 英語 1 行)       |
| PR 本文        | roppoh の `.github/pull_request_template.md` の構成に従う                    |
| CI             | GitHub Actions 1 本(type-check + test)。roppoh のような分割は不要           |
| lint / format  | oxlint + oxfmt(roppoh と同じ。設定は最小構成で作り直す)                     |

**roppoh の `.claude/rules/**` はコピーしない。** あれは roppoh のモノレポ構造を前提にした
索引で、sengen には対応するディレクトリが無い。sengen に rule が要るなら、実装が固まってから
sengen 自身の構造に合わせて書く。

## 11. roppoh 側の後片付け

roppoh の `sim-*`(`crates/sim-core`・`crates/sim-py`・`crates/sim-proto`・`apps/sim-server`・
`apps/sim-gateway`・`packages/sim-mcp`・`packages/sim-schemas`・`packages/sim-loadtest`・
`packages/sim-train`・`proto/roppoh/sim/`)の削除は**別タスク**。この設計には含めない。

**「sengen の実装が終わる」= ローカルで `wrangler dev` から通しで遊べて、8 章のテストが緑に
なるまで。** `sengen.dev` へのデプロイはそれとは別の PR で、この片付けの前提には入れない。

**削除するなら sengen の実装が終わってから。** 0 章の参照先のうち
`packages/sim-mcp/`(MCP tool の定義とテスト、特に `wait`)は sengen を書く間ずっと必要で、
先に消すと参照が失われる。

`docs/superpowers/specs/` と `docs/superpowers/plans/` の sim 関連ドキュメントは
削除しない(`.claude/rules/superpowers.md` の方針)。

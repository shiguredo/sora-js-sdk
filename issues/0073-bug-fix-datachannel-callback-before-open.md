# メッセージング用 DataChannel の open 前に `datachannel` コールバックが発火して `sendMessage` が失敗することがある

- Priority: Medium
- Created: 2026-09-10
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-datachannel-callback-before-open
- Polished: 2026-12-17

## 目的

メッセージング用 DataChannel が実際に `open` になる前に `datachannel` コールバックが発火するため、コールバック内で `sendMessage` を呼ぶと `Messaging DataChannel is not open` で reject することがある。`datachannel` コールバックを DataChannel の `open` に紐づけ、コールバックを受け取った時点で対象 DataChannel が必ず送信可能であるようにする。

## 優先度根拠

Medium。WebSocket の `switched` メッセージと DataChannel の `open` は別トランスポートであり到着順序に保証がないため、タイミング次第で発生する。頻度は環境依存だが、メッセージング機能の基本的な使い方 (コールバックを受けてから送信する) が失敗しうる。利用者側で open になるまで待てば回避できるが、SDK 側で保証できる性質であり、`skills/sora-js-sdk/SKILL.md` の説明とも食い違っているため放置しない。

## 現状

### 発火経路

- `src/base.ts` の `onDataChannel` は `pc.ondatachannel` で受け取った `RTCDataChannel` を `soraDataChannels` に登録し、`onopen` ハンドラを設定する。WebRTC 1.0 の `Announcing a data channel instance` (6.2.3) では、リモート側の `RTCDataChannel` は `readyState` を `"open"` に設定してから `datachannel` イベントを発火する (open イベントは `datachannel` イベントの後に発火する)。仕様の注記にも `datachannel` イベントハンドラ内で送信を開始できるとあるため、`ondatachannel` の時点で既に `"open"` の場合がある。
- `src/base.ts` の `signalingOnMessageTypeSwitched` は `this.datachannels` ゲッターの全要素について `callbacks.datachannel` を発火する。
- `src/base.ts` の `datachannels` ゲッターは `soraDataChannels` への登録有無だけを見て `readyState` を確認しない。

### 問題点

- `switched` の WebSocket メッセージが対象 DataChannel の `onopen` より先に到着すると、まだ `readyState` が `"open"` でない DataChannel について `datachannel` コールバックが発火する。コールバック内で `sendMessage` を呼ぶと `Messaging DataChannel is not open` で reject する。
- `switched` の時点でまだ `pc.ondatachannel` が発火していないチャンネルは `soraDataChannels` に存在しないため `datachannel` コールバックが一切発火しない (取りこぼし)。コールバックの網羅性が保証されない。
- `ondatachannel` の時点で既に `readyState` が `"open"` のチャンネルは、`switched` 受信後に `ondatachannel` が発火した時点で送信可能である。`onopen` だけをトリガーにすると、`open` イベントを待たずに済む場合でも `datachannel` コールバックの発火が `onopen` まで遅れる (または `open` イベントが発火しない実装で取りこぼす)。
- WebSocket (`switched`) と DataChannel (`open`) は別トランスポートであり、到着順序に保証はない。
- `skills/sora-js-sdk/SKILL.md` は `datachannel` コールバックを「メッセージング用 DataChannel の open 時」と説明しており、実装の発火タイミングと一致していない。

### 再現手順

1. `Sora.connection(...).messaging(...)` で接続する
2. `connection.on("datachannel", ...)` を登録する
3. コールバック内で `connection.sendMessage(label, ...)` を呼ぶ
4. `switched` が対象 DataChannel の `onopen` より先に届くと `Messaging DataChannel is not open` で reject する

## 設計方針

- `datachannel` コールバックは「対象のメッセージング用 DataChannel が open になり送信可能になった時点」で 1 回だけ発火させる。
- 発火判定は `readyState === "open"` に紐づける。`datachannel` コールバックは次の契機で、未発火のメッセージング用 DataChannel が `readyState === "open"` かつ `signalingSwitched` が true なら 1 回だけ発火する。
  - `switched` 受信時: `soraDataChannels` に登録済みで `readyState === "open"` のチャンネル
  - `onDataChannel` 時: `ondatachannel` イベントの時点で既に `readyState === "open"` のチャンネル (WebRTC 1.0 6.2.3 では `datachannel` イベントの発火前に `readyState` が `"open"` に設定される)
  - `onopen` 時: `onDataChannel` 時点では `readyState === "open"` でなかったチャンネルが open になったとき
- 二重発火を防ぐため、`datachannel` コールバックを発火済みのラベルを `Set` で管理する。同じラベルの DataChannel が再ネゴシエーションで再作成された場合も再発火させない (後方互換)。`initializeConnection()` でリセットする。
- メッセージング用 DataChannel の判定は `datachannels` ゲッターと同じ `signalingOfferMessageDataChannels` の `^#` ラベルを使う。
- 後方互換のため、`datachannel` コールバックは従来どおり `switched` 受信後にのみ発火する (`signalingSwitched` を gate に使う)。`datachannels` ゲッターの gate と揃える。
- `switched` / `connected` コールバックの発火タイミングと順序は変えない。
- `sendMessage` の「open でなければ throw する」契約は変えない。`datachannel` コールバックを受け取った後であれば必ず送信できる状態にする。
- `dataChannelSignaling` を使わない接続での `datachannels` / `datachannel` の扱いは本 issue のスコープ外とする (現状維持)。

## 完了条件

- `switched` 受信前に open したメッセージング用 DataChannel でも、`switched` 受信時に `datachannel` コールバックが 1 回発火する
- `switched` 受信後に `ondatachannel` が発火したメッセージング用 DataChannel では、`ondatachannel` 時点で既に `readyState === "open"` ならその場で、そうでなければ `onopen` の時点で `datachannel` コールバックが 1 回発火する
- `datachannel` コールバックの発火時点で対象 DataChannel の `readyState` が `"open"` である
- 同一ラベルについて `datachannel` コールバックが複数回発火しない (再ネゴシエーションで同名ラベルの DataChannel が再作成されても再発火しない)
- `datachannel` コールバックの直後に `sendMessage` を呼んでも `Messaging DataChannel is not open` にならない
- `switched` / `connected` コールバックの既存の契約・順序が変わっていない
- E2E テスト (`e2e-tests/messaging`) で `datachannel` コールバック発火後に送信する経路を検証する。`e2e-tests/messaging/main.ts` の送信ボタン (`#send-message` と `#send-message-to-receivers`) の有効化を `connection.created` notify (`onnotify`) から `datachannel` コールバック (`ondatachannel`) 発火時に移す (現状は DataChannel の open 前に有効化されており、open 前の送信を誘発する)
- `e2e-tests/tests/messaging_receiver_connection_id_list.test.ts` の `waitForOpenMessagingDataChannelStats` にある「datachannel コールバック (#messaging li) は DataChannel が open する前に発火することがあるため」というコメントを本 issue の修正後の状態に合わせて更新する
- ローカルで `vp test run` / `vp check` / `vp exec tsc --noEmit` が通る
- `CHANGES.md` の `## develop` 直下 (`### misc` より前) に `[FIX]` を追記する

  ```
  - [FIX] メッセージング用 DataChannel が open になる前に datachannel コールバックが発火し sendMessage が失敗することがあるのを修正する
    - @voluntas
  ```

テスト戦略: AGENTS.md の「モックやスタブは絶対に利用しないこと」、および jsdom に `RTCDataChannel` 実装がないことから、`ondatachannel` / `onopen` の順序を単体テストで決定的に再現できない。E2E テストで DataChannel の open を起点に送信する経路を担保する。既存の `messaging.test.ts` は `datachannel` コールバック発火を DOM (`#messaging li`) で待ってから送信するため、`main.ts` の送信ボタン有効化を `ondatachannel` に移すことで、open 起点の送信が決定論的に検証される。

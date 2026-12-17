# 接続後の re-offer 失敗が WebSocket では握りつぶされ DataChannel では未処理 rejection になる

- Created: 2026-10-06
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-renegotiation-failure-unhandled
- Polished: 2026-12-17

## 目的

接続確立後の `type: re-offer` で `setRemoteDescription` または `createAnswer` が失敗したとき、未処理の rejection を出さず、失敗した offer を破棄して PeerConnection の signaling state を `stable` に戻す。失敗を利用者の `connect()` には混ぜない。

## 優先度根拠

Medium。WebSocket 経路はログだけで戻り、映像は古いまま続く。DataChannel 経路は同じ失敗が async の `onmessage` から未処理 rejection になる。再交渉は接続中に track の増減で起きる。

`issues/closed/0068-bug-fix-cleanup-on-offer-negotiation-failure.md` は、接続確立後の re-offer 失敗で稼働中の接続を `signalingTerminate()` しない方針を明示している。本 issue はその方針を維持し、失敗の握りつぶし、未処理 rejection、失敗後の signaling state の不整合を直す。

## 現状

`ConnectionBase.signaling` の `onmessage` は、offer を resolve したあと (`settled === true`) の例外を `onmessage-exception-post-offer` のログだけで return する。このハンドラは `monitorWebSocketEvent` が `onmessage` を差し替えないため、接続後も残る。`signalingOnMessageTypeReOffer` の失敗はここへ入る。

DataChannel の各ラベルの `onmessage` は try/catch 無し。signaling ラベルは `parseDataChannelEventData` と `JSON.parse` のあとに `await this.signalingOnMessageTypeReOffer(message)` (または `signalingOnMessageTypeClose(message)`)、stats ラベルは同じパースのあとに `await this.getStats()` と `await this.sendStatsMessage(stats)`、notify / push / rpc ラベルは同じパースのあとに `signalingOnMessageTypeNotify` / `callbacks.push` / `handleRPCResponse`、`#` ラベルはパースせず `decompressMessage` (compress のとき) のあとに `callbacks.message` を呼ぶ。`parseDataChannelEventData` と `decompressMessage` は reject しうるため、圧縮 DataChannel ではパース失敗も未処理 rejection になる。

`signalingOnMessageTypeReOffer` は `setRemoteDescription`、`createAnswer`、`sendReAnswer` の順で、失敗時のロールバックが無い。

## 設計方針

DataChannel の各 `onmessage` で、パースと後続処理の失敗を捕捉する。未処理 rejection にしない。捕捉後の DataChannel 経路の signaling / timeline ログ出力 (`writeDataChannelSignalingLog` 等) は `callbacks.signaling` / `callbacks.timeline` を呼ぶため、ユーザーコールバックの throw で失敗しうる。ログ出力自体の失敗も未処理 rejection にしない (ログ出力をさらに try で包む、または throw しない出力経路を使う)。WebSocket の post-offer の catch でも、`writeWebSocketSignalingLog` が `callbacks.signaling` を呼ぶため同じことが起きる。WebSocket の post-offer の catch 内のログ出力も try で包む (または throw しない出力経路を使う)。WebSocket の post-offer と同じく、稼働中の接続は `signalingTerminate()` しない。

`signalingOnMessageTypeReOffer` は `setRemoteDescription` → `createAnswer` → `sendReAnswer` の順に進む。途中で例外が発生したときは、失敗した段階で signaling state を決め打ちせず、その時点の `this.pc` と `this.pc.signalingState` を確認する。`this.pc` が存在し、`this.pc.signalingState` が `have-remote-offer` の場合は `setLocalDescription({ type: "rollback" })` を実行して `stable` に戻す。`stable` の場合はロールバックしない (`stable` で `setLocalDescription({ type: "rollback" })` を呼ぶと `InvalidStateError` になる)。RFC 9429 §5.7 では、rollback は `stable` を除くすべての signaling state (`have-local-offer` / `have-remote-offer` / `have-local-pranswer` / `have-remote-pranswer`) で可能とされているが、本経路で発生しうるのは `have-remote-offer` である。ロールバックは `signalingOnMessageTypeReOffer` 内で行い、`createAnswer` には入れない。初回 offer の `createAnswer` 失敗時は従来どおり `multiStream()` の catch で `signalingTerminate()` する経路を維持する。deprecated な `type: update` の失敗経路も変えない。

失敗段階ではなく state を確認する理由: `setRemoteDescription` の適用失敗時は RFC 9429 §5.10 の要求どおりエラー前の state に戻るが、`setRemoteDescription` 成功後の `writePeerConnectionTimelineLog("set-remote-description", ...)` がユーザーコールバックの throw で失敗すると、例外発生時の state は `have-remote-offer` になる。同様に、`createAnswer` の `setLocalDescription` 成功後の `writePeerConnectionTimelineLog("set-local-description", ...)` が失敗すると state は `stable` になる。`sendReAnswer` の失敗時は `createAnswer` 完了後なので `stable` である。したがって「`setRemoteDescription` の失敗なら `stable`」「`createAnswer` の失敗なら `have-remote-offer`」という決め打ちは成立しない。ロールバックの失敗で元の失敗例外を失わない。ロールバック失敗のログ出力もユーザーコールバックの throw で失敗しないようにする。

`have-remote-offer` のままでも次の `setRemoteDescription(offer)` は受けられる (RFC 9429 §5.6) が、本 issue では失敗した offer を破棄して `stable` に戻すためロールバックを実行する。

失敗を新しいコールバックにはしない。コールバック追加は `issues/pending/0078-add-signaling-message-callbacks.md` の範囲である。

## 完了条件

- DataChannel の各 `onmessage` で、パース (`parseDataChannelEventData` / `decompressMessage` / `JSON.parse`) または後続処理 (`signalingOnMessageTypeReOffer` / `signalingOnMessageTypeClose` / `signalingOnMessageTypeNotify` / `getStats` / `sendStatsMessage` / `callbacks.push` / `callbacks.message` / `handleRPCResponse`) が失敗しても未処理 rejection にならない
- WebSocket の post-offer の catch でのログ出力が、ユーザーコールバックの throw で失敗しても未処理 rejection にならない
- 失敗しても `disconnect` コールバックは発火しない (失敗を契機に `signalingTerminate()` / `abend()` / `shutdown()` を呼ばない。`type: close` の正常処理としての `disconnect` は従来どおり)
- 失敗が signaling ログに残る。ログ出力がユーザーコールバックの throw で失敗しても未処理 rejection にならない
- re-offer の失敗後、signaling state が `have-remote-offer` だった場合は `stable` に戻る (ロールバックの失敗で元の失敗例外を失わない)
- 失敗後に次の re-offer を処理できる。`setRemoteDescription` が `InvalidStateError` で連続失敗しない
- 初回 offer の失敗で `connect()` を reject して `signalingTerminate()` する経路は変えない
- deprecated な `type: update` の失敗経路は変えない

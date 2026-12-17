# 初期接続が connectionState / iceConnectionState の failed を見ずに connectionTimeout まで待つ

- Created: 2026-10-06
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-connect-ignores-connection-state-failed
- Polished: 2026-12-17

## 目的

answer 送信後に `RTCPeerConnection.connectionState` または `iceConnectionState` が `"failed"` になったら、`connectionTimeout` を待たずに `connect()` を失敗させる。

## 優先度根拠

Medium。既定の `connectionTimeout` は 60000 ms である。ICE や DTLS がすでに失敗していても、`connect()` はその満了まで `"Signaling connection timeout"` として返る。`connectionTimeout` を 0 以下にするとタイマーが作られず、失敗したまま `connect()` が終わらない。

接続確立後の `failed` は `monitorPeerConnectionState` が `abendPeerConnectionState` する。本 issue は、その監視が付く前の初期接続だけを対象にする。

## 現状

`ConnectionBase.waitChangeConnectionStateConnected` が interval を止めるのは `this.pc` が null のときと `connectionState === "connected"` のときだけである。`"failed"` / `"disconnected"` / `"closed"` では 10 ms 間隔のまま待ち続ける。

`ConnectionBase.onIceCandidate` が resolve するのは `iceConnectionState === "connected"` か `event.candidate === null` のときだけである。`"failed"` では reject しない。

`connectionState` の `"failed"` を見る `monitorPeerConnectionState` は、`connect()` の `Promise.race` が成功したあとでしか設定されない。

`setConnectionTimeout` は `connectionTimeout > 0` のときだけタイマーを張る。0 以下では失敗を打ち切る経路が無い。

`publisher.ts` / `subscriber.ts` / `messaging.ts` の `multiStream` は offer 交渉中の例外で `signalingTerminate()` するが、`await this.waitChangeConnectionStateConnected()` はその `try` の外で呼ばれる。既存の失敗経路のクリーンアップはこの関数の reject には適用されない。

## 設計方針

初期接続中に `connectionState === "failed"` または `iceConnectionState === "failed"` になったら、その接続試行を失敗として終える。失敗検出は `onIceCandidate` と `waitChangeConnectionStateConnected` の両方に必要である。`skipIceCandidateEvent` が false のときは `onIceCandidate` が resolve するまで `waitChangeConnectionStateConnected` へ進まないため、`onIceCandidate` 側でも両 state の `"failed"` を検出して reject しなければならない。`skipIceCandidateEvent` が true のときは `onIceCandidate` 自体が呼ばれないため、`waitChangeConnectionStateConnected` 側の検出が必須である。

接続試行を終えるときは、`connect()` の reject が利用者へ届くまでに `signalingTerminate()` でクリーンアップする。`onIceCandidate` からの reject は、その Promise が reject されたあと `multiStream` の `catch` が `signalingTerminate()` を呼んで再 throw するため既存のクリーンアップが効く。`waitChangeConnectionStateConnected` は `multiStream` の `try` の外で呼ばれ、既存の `catch` のクリーンアップが適用されないため、同関数内で interval を止めて `signalingTerminate()` を呼んでから reject する (publisher / subscriber / messaging 共通)。

初期接続中の `"failed"` は `connect()` の reject で終え、`callbacks.disconnect` は発火しない。切断通知の発火元は `issues/pending/0030-refactor-abend-shutdown-idempotency.md` が対象とする切断 4 系統に留める。`monitorPeerConnectionState` を初期接続中に付けてはいけない。

reject のエラーは `"Signaling connection timeout"` と区別できるようにする。`ConnectError` の `reason` を `connectionState === "failed"` では `"CONNECTION-STATE-FAILED"`、`iceConnectionState === "failed"` では `"ICE-CONNECTION-STATE-FAILED"` とし、両方が成立した場合は `"CONNECTION-STATE-FAILED"` を優先する。`callbacks.timeout()` は発火しない。

成功した接続に付ける `monitorPeerConnectionState` の 10 秒 `disconnected` 判定は変えない。

`connectionTimeout <= 0` は「タイムアウト無し」のままにする。その場合でも `"failed"` では `connect()` が reject する。

`connectionState === undefined` の環境では、`waitChangeConnectionStateConnected` の既存の早期 resolve を維持する。この環境では初期接続の完了待ちをしないため、`waitChangeConnectionStateConnected` の interval による `"failed"` 検出は `connectionState` が実装されている環境を対象とする。

空文字の ICE candidate の扱いは `issues/closed/0112-bug-fix-firefox-empty-ice-candidate.md` で仕様どおりとして変更しない結論になっている。本 issue では終端判定の条件を変えない。

`connect()` の宙吊りとタイムアウト・`disconnect()` による中断は `issues/0094-bug-fix-abort-inflight-connect.md` が扱う。本 issue は初期接続中の `"failed"` 検出だけを担当し、同じ `onIceCandidate` / `waitChangeConnectionStateConnected` を変更する 0094 の中止条件は追加しない。

## 完了条件

- `connectionState` が実装されている環境で、answer 送信後に `connectionState` が `"failed"` になると、`connectionTimeout` より前に `connect()` が reject する
- 同環境で `iceConnectionState` が `"failed"` になると、同じく `connect()` が reject する
- `connectionState` が実装されている環境で、`skipIceCandidateEvent` が false のときは `onIceCandidate` の待機中でも、true のときは `waitChangeConnectionStateConnected` の待機中でも、`"failed"` なら `connect()` が reject する
- `connectionState` が実装されている環境で、`connectionTimeout` が 0 以下でも、`"failed"` なら `connect()` が reject する
- `"connected"` になるまで待つ既存の成功経路は維持する
- 接続確立後の `monitorPeerConnectionState` の切断条件は変えない
- `"failed"` で reject したあと、その接続試行の WebSocket と `RTCPeerConnection` が close され、再 `connect()` を妨げない
- 初期接続中の `"failed"` では `callbacks.disconnect` を発火しない
- reject は `"Signaling connection timeout"` と区別でき (`ConnectError` の `reason` が `"CONNECTION-STATE-FAILED"` / `"ICE-CONNECTION-STATE-FAILED"`)、`callbacks.timeout()` は発火しない
- モックは使わない。ICE の `"failed"` をユニットテストで再現できない経路は、上記の制御フローがソース上で辿れることを完了条件にする

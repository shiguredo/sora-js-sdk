# signalingTerminate() が DataChannel の onclose を外さずに close() し、次の接続を disconnect() する

- Created: 2026-10-06
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-signaling-terminate-datachannel-onclose
- Polished: 2026-12-17

## 目的

`signalingTerminate()` が DataChannel を閉じるとき、`onclose` が後から `disconnect()` を呼ばないようにする。接続失敗のあとで始まった次の `connect()` を、遅延した `onclose` が破棄しないようにする。

## 優先度根拠

Medium。answer 後に DataChannel が開いた状態で、接続処理の途中に `signalingTerminate()` が呼ばれると、`close()` の `onclose` は非同期で届く。そのハンドラは `disconnect()` であり、その時点の `this.ws` と `this.pc` を切断する。接続処理中は `signaling()` の WebSocket `onclose` と、`monitorSignalingWebSocketEvent()` の WebSocket `onclose` / `onerror` が `signalingTerminate()` を呼ぶ。

`issues/pending/0043-bug-fix-signaling-terminate-leaks-ws-handlers.md` は `signalingTerminate()` の WebSocket ハンドラ (`onclose` / `onmessage` / `onerror`) を対象にしており、DataChannel のハンドラは含まない。

## 現状

`ConnectionBase.signalingTerminate` は `soraDataChannels` の各チャネルを `close()` してから Map から消す。`onclose` / `onerror` / `onmessage` は外さない。

`onDataChannel` が付けた `onclose` は `disconnect()`、`onerror` は `abend()` を呼ぶ。`abend` / `shutdown` / `forceCloseDataChannels` は閉じる前にハンドラを外すかログ専用に差し替え、`disconnectDataChannel` も `disconnect()` / `abend()` を呼ばない待ち用ハンドラへ差し替える。`signalingTerminate` だけが `onDataChannel` のハンドラを残したまま `close()` する。

`close()` による `onclose` は非同期的に届くため、`soraDataChannels` から削除して `initializeConnection()` したあとに配送される。次の `connect()` がすでに `this.ws` / `this.pc` を代入していれば、その `onclose` の `disconnect()` が新しいセッションを切る。

## 設計方針

`signalingTerminate` は `close()` の前に、各 DataChannel の `onclose` を `shutdown` と同じログ専用ハンドラへ差し替え、`onerror` と `onmessage` を `null` にする。ログ専用の `onclose` は `writeDataChannelTimelineLog("onclose", channel)` と `this.trace("CLOSE DATA CHANNEL", channel.label)` だけを行い、`disconnect()` も `abend()` も呼ばない。

0043 の WebSocket ハンドラ解除は本 issue の完了条件に含めない。同じ関数を触るため、0043 が先に入った場合は DataChannel 側の解除だけを追加する。

## 完了条件

- `signalingTerminate()` が閉じた DataChannel に後から届く `onclose` が `disconnect()` を呼ばない
- その DataChannel に後から届く `onerror` が `abend()` を呼ばない
- その DataChannel に後から届く `onmessage` が処理されない
- answer 後の接続失敗に続いて `connect()` したとき、前の DataChannel の `onclose` で新しい `this.ws` / `this.pc` が close されない
- `shutdown()` / `disconnect()` の既存の `onclose` / `onerror` / `onmessage` の解除・差し替え動作は維持する

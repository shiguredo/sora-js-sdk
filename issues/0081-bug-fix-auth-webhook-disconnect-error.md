# 認証ウェブフックで接続拒否されたときの認証エラーを利用者に伝える経路を整理して明記する

- Priority: High
- Created: 2026-09-11
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-auth-webhook-disconnect-error
- Polished: 2026-12-17

## 目的

`auth_webhook` が `{"allowed": false}` を返して接続が拒否されたとき、利用者が認証エラーの原因 (接続確立前の切断なので WebSocket close 時に Sora が返す code / reason) を判別できるようにする。

接続確立前の拒否では `disconnect` callback は発火しない。このため「エラーが取れない」と報告されてきたが、ソース照合の結果、SDK は `connect()` の reject (`ConnectError`) に WebSocket close の code / reason を入れて伝える経路を持っている。したがって本 issue の作業は、伝達経路を仕様として確定・明記し、誤解を解消することである。

## 優先度根拠

High。認証エラーはアプリケーションがユーザーにエラー表示する必要がある代表的な失敗であり、原因が判別できないと問い合わせ対応や再試行判断ができない。SDK の `connect()` reject (`ConnectError`) に理由が入ることはコード上は実現しているが、この契約が利用者向けに明記されておらず、サンプルも対応していないため、実際に判別できている利用者は限られる。

- 旧 GitHub issue のコメントで「最優先で確認する必要あり」とされていた (元 issue は参照できず原文は未確認。当時の SDK / サンプルの挙動は下記のとおり git 履歴で照合した)

## 現状

検証は 2026-09-14 時点の `develop` と git 履歴との照合で行い、2026-12-17 時点の `develop` でも同じ挙動であることを再確認した。

### 接続確立前の失敗は connect() の reject で伝わる

- `src/base.ts` の `signaling()` は `ws.onclose` で `ConnectError` を reject する。`ConnectError.code` / `ConnectError.reason` には `CloseEvent` の code / reason が入り、`message` には `Signaling failed. CloseEventCode:${event.code} CloseEventReason:'${event.reason}'` が入る
- 同様の `ConnectError` は `src/base.ts` の `getSignalingWebSocket()` (単一 URL 経路) と `monitorSignalingWebSocketEvent()` でも reject される。`connect()` は `Promise.race` 経由で最初の reject を受け取るため、認証拒否 (WebSocket が open したあとの close) ではいずれの経路でも利用者には同じ内容 (code / reason を持つ `ConnectError`) が届く。なお複数 URL 候補で open 前に接続が失敗した場合は候補ごとの理由が reject 値から失われる点があり、それは `issues/0093-bug-fix-preserve-caught-error-on-connect.md` で扱う (認証拒否は open 後に発生するため本 issue の対象ではない)
- したがって認証拒否による WebSocket 切断は、利用者からは `connect()` の reject として観測される。`ConnectError` は `src/sora.ts` から export されておらず、利用者は `error.name === "ConnectError"` と `error.code` / `error.reason` で判別する (closed issue `issues/closed/0021-refactor-connect-error-constructor.md` の方針と同じ)
- この挙動は 2024-08 時点でも同じである。git 履歴の `packages/sdk/src/base.ts` (当時の構成) の `signaling()` が `error.code = event.code` / `error.reason = event.reason` を設定して reject していた

### disconnect callback は発火しない (設計上の挙動)

- `src/publisher.ts` / `src/subscriber.ts` / `src/messaging.ts` の `connect()` は、`Promise.race([multiStream(), setConnectionTimeout(), monitorSignalingWebSocketEvent()])` が resolve した後で `monitorWebSocketEvent()` を呼ぶ
- `monitorWebSocketEvent()` が `shutdown()` / `abend()` 経由で `callbacks.disconnect` を発火するため、接続確立前に WebSocket が閉じられる認証拒否では `disconnect` callback は発火しない
- 接続していないのに `disconnect` を発火させるのは接続状態の契約と食い違うため、これは SDK のバグではなく、本 issue で発火させない仕様として確定する。ただし、その旨は現時点で利用者向けに明記されていない

### 2024-08 時点のサンプルの状況

- 元 issue の再現対象は、当時このリポジトリにあった `examples/recvonly/main.mts` である (git 履歴 `fac46df3` (2024-08-18) で確認)
- 当該ファイルは `connect()` の reject を catch しておらず (`client.connect()` を await するだけ)、`disconnect` callback も登録していなかった
- したがって認証エラーの reason はどこにも表示されず、「エラーが取れない」という報告になった。SDK 側ではなくサンプル側の取りこぼしである
- サンプルは git 履歴 `5879e723` (2025-01-11) でこのリポジトリから削除され、sora-js-sdk-examples へ移管された

## 確認手順

1. `auth_webhook` が `{"allowed": false, "reason": "AUTH-ERROR"}` を 200 OK で返すように設定して Sora を起動する
2. `sora-js-sdk-examples` の `recvonly/main.ts` を確認用にローカルで一時変更し、`connect()` 呼び出しを try / catch して reject 時の `error.name` / `error.code` / `error.reason` / `error.message` をコンソールへ出力し、`connection.on("disconnect", ...)` で `disconnect` callback が発火したこともコンソールへ出力するようにする (サンプルリポジトリへのコミットはしない)
3. サンプルを起動して connect ボタンを押下し、`connect()` の reject の内容を確認する
4. `disconnect` callback が発火しないことを確認する
5. 対照として `{"allowed": true}` にすると接続後に disconnect ボタンで切断でき、そのときは `disconnect` callback が発火する

## 設計方針

以下を決定済みとする。

- **接続確立前の失敗は `connect()` の reject (`ConnectError`) で伝える**: 現行の挙動を仕様として確定する。接続確立前の失敗は `connect()` が reject し、`ConnectError.code` / `ConnectError.reason` に WebSocket の `CloseEvent` の code / reason が入る。利用者は `error.name === "ConnectError"` と `error.code` / `error.reason` で判別する。この契約を `ConnectionPublisher.connect` / `ConnectionSubscriber.connect` / `ConnectionMessaging.connect` の TypeDoc JSDoc に明記する
- **`ConnectError` は `src/sora.ts` から export しない**: 現行どおり公開エントリからは export せず、closed issue `issues/closed/0021-refactor-connect-error-constructor.md` で確定した「`error.name === "ConnectError"` で判別する」方針を維持する。実体は `Sora` のみでクラスや型は type-only エクスポートとする `skills/sora-js-sdk/SKILL.md` の記載とも整合する。export が必要になった場合は別 issue で扱う
- **接続確立前は `disconnect` callback を発火しない**: 接続していない状態で `disconnect` を発火させない現行の挙動を仕様として確定する。接続確立前の失敗は `connect()` の reject のみで通知し、`disconnect` callback は接続確立後に発火する。この発火条件を `src/types.ts` の `Callbacks.disconnect` と `src/base.ts` の `ConnectionBase.on` の JSDoc に明記する
- **Sora が auth_webhook 拒否時に返す WebSocket close code / reason**: 本リポジトリの旧実装では、認証エラーの扱いが変遷している。git 履歴 `138c2579` (2015-11-18、「認証エラーは 4401 固定にする」) では close code を 4401 固定で判定して `onError(e.reason)` に reason を渡していたが、`9525ab3c` (2015-12-01) で `onError(e)` に変更され、`937f6acc` (2016-02-02、「ステータスコードが 440x の場合は全て reject する」) で 440 系全体の判定に変わった。さらに `6f7aa36d` (2017-03-07、「sora.js で WebRTC の処理をすべてやるように修正する」) で 440 系の判定自体が廃止され、以後は接続確立前の close を code によらず `reject(e)` (CloseEvent 全体) で伝える形だった。現行 Sora の close code / reason を実機で確認し、確認結果を本 issue に記録する
- **サンプル修正は本 issue のスコープ外**: sora-js-sdk-examples 側で `connect()` の reject をハンドリングする修正は別リポジトリの話であり、本 issue では扱わない

## 完了条件

- `auth_webhook` 設定済みの Sora で拒否時の WebSocket close code / reason を確認し、`connect()` の reject から `ConnectError.code` / `ConnectError.reason` に同じ値が入ることを確認する (確認結果は本 issue に記録する)
- 伝達経路 (接続確立前は `connect()` の reject、確立後は `disconnect` callback) を仕様として確定し、`src/publisher.ts` の `ConnectionPublisher.connect`、`src/subscriber.ts` の `ConnectionSubscriber.connect`、`src/messaging.ts` の `ConnectionMessaging.connect` の TypeDoc JSDoc に、接続確立前の失敗は `ConnectError` で reject され、`error.name === "ConnectError"` と `error.code` / `error.reason` で判別できることを明記する
- `ConnectError` は `src/sora.ts` から export しない (現行どおり)
- 接続確立前では `disconnect` callback が発火しないことと、接続確立後にのみ発火することを、`src/types.ts` の `Callbacks.disconnect` と `src/base.ts` の `ConnectionBase.on` の JSDoc に明記する
- 確認の結果、現行 Sora の close code / reason が旧実装で扱われていた 440 系と異なる場合も、その旨を確認結果とともに明記する

## テスト方針

- Sora 側の `auth_webhook` 設定が必要であり、現行の e2e-tests は `auth_webhook` を設定した Sora を用意する手順を持っていないため、E2E テストの追加が難しい。確認手順と結果を本 issue に残す (手動確認)
- モック / スタブは利用しない (AGENTS.md)

# timeline / signaling イベントと DataChannel 失敗ログでエラーの name / code / reason が失われる

- Priority: Medium
- Created: 2026-09-30
- Completed: {YYYY-MM-DD}
- Branch: feature/fix-preserve-error-details-in-logs
- Polished: 2026-12-17

## 目的

SDK がエラーを timeline / signaling イベントやログとして外部へ出すとき、`Error` の `name` / `code` / `reason` が欠落して原因を特定できない問題を解消する。表示側が参照できる情報が SDK の出力に残っていないという点で、sora-devtools で発生した「`getUserMedia` の `OverconstrainedError` がエラーポップアップに何も表示されない」問題と同じ型の不具合である。

## 優先度根拠

Medium。接続の成否には影響しないが、障害調査の一次情報が欠落し、利用側に回避策がない。

- `timeline` / `signaling` イベントは sora-devtools などが原因表示に使う一次情報である。`ConnectError` を data に渡している経路では `name` が `"Error"` に化け、`code` / `reason` が消える。同じ失敗が `connect()` の reject では `code` / `reason` 付きで取得できるため、SDK 内部で情報が落ちていると言える。
- 同じ `onclose` イベントでも経路によって data の形が変わり、解析側で統一的に扱えない。
- DataChannel の send 失敗ログは `message` しか記録しないため、WebKit のように message が汎用的な文言しか返さない環境では例外の種別すら残らない。

## 現状

### timeline / signaling イベントの data は structuredClone で複製される

`src/utils.ts` の `createTimelineEvent` / `createSignalingEvent` は data を `structuredClone` で複製する。

```ts
const event = new Event(eventType) as TimelineEvent;
// data をコピーする
try {
  event.data = structuredClone(data);
} catch {
  event.data = data;
}
```

`src/base.ts` の `getSignalingWebSocket` / `signaling` / `monitorSignalingWebSocketEvent` は `ws.onclose` で組み立てた `ConnectError` を `writeWebSocketTimelineLog("onclose", error)` に渡し、`monitorSignalingWebSocketEvent` の `ws.onerror` は `writeWebSocketSignalingLog("onerror", error)` に渡す。

`src/utils.ts` の `ConnectError` は `name` / `code` / `reason` を own property として持つが、HTML の structured clone は Error オブジェクトを `name` / `message` / `stack` / `cause` だけを持つ `Error` として複製するため、次が失われる。

- `code` / `reason` (own property) は複製されない
- `name` は標準の Error 名 (`Error` / `TypeError` など) 以外だと `"Error"` に置き換えられる
- 複製後のプロトタイプは `Error.prototype` になり `instanceof ConnectError` も偽になる

`message` (と `stack`。複製されることは Chromium で確認) は残るため、message にコードと理由を埋め込んでいる close 経路では文字列から読み取れるが、機械的に参照できる `code` / `reason` は失われる。

### 実測 (2026-09-30、dist/sora.js = 2026.2.0-canary.0、Chromium / WebKit)

到達できないポートへ `connect()` して失敗させ、`on("timeline")` で受け取った `onclose` イベントを調べた結果。

| 対象                                   | `constructor.name` | `name`           | `message`                                                   | `code`      | `reason`    |
| :------------------------------------- | :----------------- | :--------------- | :---------------------------------------------------------- | :---------- | :---------- |
| `connect()` の reject (`ConnectError`) | `ConnectError`     | `"ConnectError"` | `Signaling failed. CloseEventCode:1006 CloseEventReason:''` | `1006`      | `""`        |
| timeline の `onclose` イベント data    | `Error`            | `"Error"`        | `Signaling failed. CloseEventCode:1006 CloseEventReason:''` | `undefined` | `undefined` |

`structuredClone` の挙動は Chromium / WebKit の両方で同じであることを確認している (Error 派生 + own property のオブジェクトを複製すると `name` が `"Error"` になり own property は消える)。

### 同じ onclose でも data の形が経路で異なる

`src/base.ts` の `abend` / `abendPeerConnectionState` / `monitorWebSocketEvent` / `disconnectWebSocket` / `disconnect` は同じ `onclose` に `{ code, reason }` の plain object を渡しており、上記の `ConnectError` を渡す経路と data の形が異なる。

### DataChannel send 失敗ログは message のみ

`src/base.ts` の `abend` と `disconnectDataChannel` は DataChannel `send` の失敗を次の形でログに記録する (計 4 箇所)。

```ts
} catch (error) {
  const errorMessage = (error as Error).message;
  this.writeDataChannelSignalingLog(
    "failed-to-send-disconnect",
    this.soraDataChannels["signaling"],
    errorMessage,
  );
}
```

`RTCDataChannel` を close して `send()` を呼んだときの実測 (Chromium / WebKit)。

| ブラウザ | `name`              | `message`                                                                               |
| :------- | :------------------ | :-------------------------------------------------------------------------------------- |
| Chromium | `InvalidStateError` | `Failed to execute 'send' on 'RTCDataChannel': RTCDataChannel.readyState is not 'open'` |
| WebKit   | `InvalidStateError` | `The object is in an invalid state.`                                                    |

WebKit では記録された message から例外の種別が分からない。

## 再現手順

### 手動 (Sora サーバー不要)

1. `vp pack` で `dist/sora.js` をビルドし、SDK を読み込んだページをブラウザで開く
2. 誰も listen していないポートへ `connect()` する (Chrome がブロックする低位ポートを避けて高位ポートを使う)

```js
const connection = Sora.connection("ws://127.0.0.1:65535/signaling").recvonly("sora");
connection.on("timeline", (event) => {
  if (event.type !== "onclose") {
    return;
  }
  const data = event.data;
  // name / message / code / reason はプロパティ参照でしか取得できない
  // (JSON.stringify は "{}"、Object.keys とスプレッドは [] になる)
  console.log(data.constructor.name, data.name, data.code, data.reason);
  // 現状: Error Error undefined undefined
  // 期待: Object ConnectError 1006 ""
});
try {
  await connection.connect();
} catch (error) {
  console.log(error.name, error.code, error.reason);
  // 現状: ConnectError 1006 "" (同じ失敗が reject では取得できる)
}
```

### E2E テストとしての再現 (2026-09-30 時点の develop で失敗することを確認済み)

Sora サーバーもモックも不要で、到達できないポートへ接続するだけで再現できる。`e2e-tests/` に fixture とテストを追加する (名前は例)。

fixture (`e2e-tests/connect_error_timeline/main.ts`) の要点:

```ts
import Sora from "sora-js-sdk";
import { setSoraJsSdkVersion } from "../src/misc";

setSoraJsSdkVersion();

const signalingUrl = new URLSearchParams(window.location.search).get("signalingUrl") ?? "";
const connection = Sora.connection(signalingUrl).recvonly("sora");
const oncloseEvents: Array<Record<string, unknown>> = [];
connection.on("timeline", (event) => {
  if (event.type !== "onclose") {
    return;
  }
  const data = event.data as (Error & { code?: number; reason?: string }) | undefined;
  oncloseEvents.push({
    constructorName: data?.constructor?.name,
    name: data?.name,
    message: data?.message,
    code: data?.code ?? null,
    reason: data?.reason ?? null,
    ownKeys: data === undefined ? null : Object.keys(data),
  });
});

document.querySelector("#connect")?.addEventListener("click", async () => {
  try {
    await connection.connect();
  } catch {
    // reject 側は別途確認する
  }
  const timelineElement = document.querySelector<HTMLElement>("#timeline");
  if (timelineElement) {
    timelineElement.dataset.onclose = JSON.stringify(oncloseEvents);
  }
});
```

HTML (`e2e-tests/connect_error_timeline/index.html`) には `#connect` ボタン、`#timeline`、`#sora-js-sdk-version` 要素を置くこと。

テスト (`e2e-tests/tests/connect_error_timeline.test.ts`):

```ts
import { createServer } from "node:http";
import type { AddressInfo } from "node:net";
import { expect, test } from "@playwright/test";
import { checkSoraVersion, unsupportedVersionSkipReason } from "./helper";

// 誰も listen していないポートを確保する (実サーバーを立てて閉じるだけで、モックは使わない)
const reserveClosedPort = async (): Promise<number> => {
  const server = createServer();
  await new Promise<void>((resolve) => {
    server.listen(0, "127.0.0.1", resolve);
  });
  const address = server.address() as AddressInfo;
  await new Promise<void>((resolve) => {
    server.close(() => resolve());
  });
  return address.port;
};

test("接続失敗時の timeline onclose イベント data から name / code / reason を取得できる", async ({
  browser,
}) => {
  const port = await reserveClosedPort();
  const page = await browser.newPage();
  await page.goto(
    `http://localhost:9000/connect_error_timeline/?signalingUrl=${encodeURIComponent(
      `ws://127.0.0.1:${port}/signaling`,
    )}`,
  );

  // バージョンチェック (この修正が入る 2026.2.0 以降のみ実行する)
  const versionCheck = await checkSoraVersion(page, {
    featureName: "timeline onclose error details",
    majorVersion: 2026,
    minorVersion: 2,
  });
  test.skip(!versionCheck.isSupported, unsupportedVersionSkipReason(versionCheck.skipReason));

  await page.click("#connect");
  // 結果は #timeline の data 属性に書き込むため、属性の存在を待つ
  await page.waitForSelector("#timeline[data-onclose]", { timeout: 10000 });
  const oncloseEvents = JSON.parse((await page.getAttribute("#timeline", "data-onclose")) ?? "[]");
  console.log(`timelineOnclose=${JSON.stringify(oncloseEvents)}`);

  expect(oncloseEvents).toHaveLength(1);
  expect(oncloseEvents[0]).toMatchObject({ name: "ConnectError", code: 1006, reason: "" });
  await page.close();
});
```

`checkSoraVersion` を使うため、fixture には `#sora-js-sdk-version` と `setSoraJsSdkVersion()` (`e2e-tests/src/misc.ts`) を含めること。バージョンガードが無いと、公開済みの旧バージョンを検証する npm-pkg-e2e-test (`.github/workflows/npm-pkg-e2e-test.yml`) がこのテストで常に失敗する (rpc.test.ts と同じ方式)。

実行: `vp exec playwright test --project=Chromium --retries=0 e2e-tests/tests/connect_error_timeline.test.ts` (playwright.config.ts の `webServer` が `e2e-dev` を起動する)

現状の結果 (実測)。reject 側には情報が残るが、timeline イベント側だけが失われる (`constructorName` が `"_"` なのは dist ビルドでクラス名が minify されるため)。

```text
reject={"constructorName":"_","isError":true,"message":"Signaling failed. CloseEventCode:1006 CloseEventReason:''","name":"ConnectError","code":1006,"reason":"","hasCause":false}
timelineOnclose=[{"constructorName":"Error","name":"Error","message":"Signaling failed. CloseEventCode:1006 CloseEventReason:''","code":null,"reason":null,"ownKeys":[]}]

- Expected  - 3
+ Received  + 3
  Object {
-   "code": 1006,
-   "name": "ConnectError",
-   "reason": "",
+   "code": null,
+   "name": "Error",
+   "reason": null,
  }
```

このテストは現状では失敗するため、そのまま develop に入れると E2E の CI が赤くなる。修正 PR で追加する (先にテストを入れる場合は Playwright の `test.fail()` を付けておき、修正時に外す)。

## 設計方針

- `src/utils.ts` に、`unknown` からエラー詳細の plain object (`{ name, message, code?, reason? }`) を組み立てる内部ヘルパを追加する。`Error` と `DOMException` は `name` / `message` を保持し、`code` / `reason` は数値・文字列のプロパティがある場合だけ含める。`Error` でも `DOMException` でもない値は `String(value)` を message にした詳細を返し、message が `undefined` のままにならないようにする。
- `writeWebSocketTimelineLog("onclose", error)` (単一 URL 経路の `getSignalingWebSocket`、`signaling`、`monitorSignalingWebSocketEvent`) と `writeWebSocketSignalingLog("onerror", error)` (`monitorSignalingWebSocketEvent`) は `Error` をそのまま渡さず、上記ヘルパの結果を渡す。`monitorWebSocketEvent` の `ws.onerror` は data を渡していないため本 issue では変更しない。timeline / signaling イベントはログ用途であり、公開 API の型 (`TimelineEvent.data` / `SignalingEvent.data` は `unknown`) は変更しない。
- 0074 は pending で、WebSocket シグナリングログの形式統一はまだ結論が出ていない。本 issue では形式の統一は行わず、既存の経路ごとの形を維持したままエラー詳細だけが失われないようにする (単一 URL 経路の `onclose` は `{ name, message, code, reason }`、`abend` などの `onclose` は `{ code, reason }` のまま)。0074 が closed になっている場合は 0074 の形式に従う。
- DataChannel send 失敗ログは、上記ヘルパの結果 (`{ name, message }` の plain object) を `writeDataChannelSignalingLog` に渡し、`name` と `message` の両方が記録されるようにする。`Error` 以外の値が throw された場合もヘルパが `String(value)` を message にするため、値が失われない。
- `ConnectError` を export するかどうかは 0081 の判断に従い、本 issue では変更しない。

## 完了条件

- 単一 URL 経路で `connect()` が失敗したとき、`timeline` の `onclose` イベント data から `name` / `message` / `code` / `reason` を取得できる
- `monitorSignalingWebSocketEvent` の `signaling` の `onerror` イベント data から `name` / `message` を取得できる (`monitorWebSocketEvent` の `ws.onerror` は data を渡していないため本 issue では変更しない)
- 単一 URL 経路の `onclose` イベント data にエラー詳細 (`name` / `message` / `code` / `reason`) が含まれ、`abend` などの `onclose` 経路でも `code` / `reason` が失われない (形式の統一は 0074 に従う。0074 が pending の場合は経路ごとの形式のままでよい)
- DataChannel send 失敗ログに `name` と `message` の両方が含まれる
- `Error` 以外の値が throw された場合もログに値が残る (message が `undefined` にならない)
- `TimelineEvent` / `SignalingEvent` の型と公開 API に変更が無い
- 追加したヘルパの単体テストが追加されている (`Error` / `DOMException` / `Error` 以外の値のそれぞれについて期待する `{ name, message, code?, reason? }` を検証する)
- ヘルパの結果を `createTimelineEvent` / `createSignalingEvent` に渡したときに `structuredClone` 後も data が詳細を保持することの単体テストが追加されている
- 再現手順に記載した E2E テストが `e2e-tests/` に追加され、通ること
- `vp test run` / `vp check` / `vp exec tsc --noEmit` が通る
- `CHANGES.md` の `## develop` に `[FIX]` が追記されている

テスト戦略: 追加するヘルパは jsdom 上で実行できるため、`Error` / `DOMException` / `Error` 以外の値 (文字列・`undefined` など) を渡したときの戻り値を単体テストで検証する。`createTimelineEvent` / `createSignalingEvent` にヘルパの結果を渡したときに `structuredClone` 後も data が詳細を保持することも単体テストで検証する。WebSocket の `onclose` から `ConnectError` が組み立てられる経路は、再現手順に記載した E2E テスト (到達できないポートへの接続) で検証する。

## 解決方法

完了時に記載する。

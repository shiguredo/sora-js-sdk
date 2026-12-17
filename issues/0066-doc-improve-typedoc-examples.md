# typedoc の @example を充実させる

- Priority: Medium
- Created: 2026-06-23
- Completed: {YYYY-MM-DD}
- Model: Opus 4.7
- Branch: feature/update-typedoc-examples
- Polished: 2026-12-17
- Deps-Open: 0089

## 目的

`src/sora.ts` / `src/publisher.ts` / `src/subscriber.ts` / `src/messaging.ts` / `src/base.ts` の JSDoc に書かれている `@example` を、利用シナリオが伝わる粒度に揃えて充実させる。`on()` のイベント kind 別の典型例や、`sendMessage` のように現状 `@example` が書かれていない公開メソッドにも例を追加する。コードフェンスの言語指定を ` ```typescript ` に統一する。

## 優先度根拠

Medium。0063 (typedoc 生成物の GitHub Pages デプロイ) は 2026-09-15 に closed 済みで、API ドキュメントは `https://shiguredo.github.io/sora-js-sdk/` で配信されている (0063 の検証結果でトップページ他が 200 を返すことを確認済み)。`@example` は typedoc 出力でメソッドカードに直接表示されるため、利用者の初手の理解度に直結する。なお、利用者の主導線は README.md の「API 一覧」が指す内部ドキュメントサイト (`https://sora-js-sdk.shiguredo.jp/api.html`) であり、GitHub Pages への一本化は 0063 のスコープ外 (内部ドキュメント側のリンク書き換え) の完了後になる。一方で SDK 本体の挙動には影響せず緊急性は無いため High ではなく Medium。0063 マージ待ちは解消済みであり、実装自体は 0089 の解消を待たずに着手できる。ただし完了条件にある `vp run doc` での確認は open の 0089 の解消後に実施する。

## 現状

### typedoc 設定と公開対象

- `typedoc.json` (リポジトリルート) の `entryPoints` は `./src/sora.ts`、`excludePrivate: true` / `excludeProtected: true`。`@public` の有無に関係なく、クラスの `public` メソッドは出力される
- 出力対象になる公開クラス: `SoraConnection` (`src/sora.ts`)、`ConnectionPublisher` (`src/publisher.ts`)、`ConnectionSubscriber` (`src/subscriber.ts`)、`ConnectionMessaging` (`src/messaging.ts`)、`ConnectionBase` (`src/base.ts`)。いずれも `export type` で再 export されるため、typedoc 0.28.20 では `interfaces/` 配下に出力される (`classes/` ディレクトリは生成されない。0063 の検証結果どおり)

### 既存 `@example` の状況

`rg -n "@example" src/` で確認した合計 18 箇所の `@example` がある。

- `src/sora.ts` の `SoraConnection.sendrecv` / `sendonly` / `recvonly` / `messaging` と `Sora.connection` (5 箇所)。いずれも 1 〜 2 行
- `src/publisher.ts` の `ConnectionPublisher.connect`。`getUserMedia` → `connect` の 3 行
- `src/subscriber.ts` の `ConnectionSubscriber.connect`。2 行
- `src/messaging.ts` の `ConnectionMessaging.connect`。2 行
- `src/base.ts` の `ConnectionBase.on` / `stopAudioTrack` (@deprecated) / `removeAudioTrack` / `stopVideoTrack` (@deprecated) / `removeVideoTrack` / `replaceAudioTrack` / `replaceVideoTrack` / `disconnect`
- `src/base.ts` の `ConnectionBase.rpc`。1 行
- `src/base.ts` の `ConnectionBase.sendMessageToReceivers`。0125 で追加された 1 例

### 言語指定の混在

- ` ```typescript ` 指定: `src/sora.ts` (5 箇所)、`src/publisher.ts`、`src/subscriber.ts`、`src/messaging.ts`、`src/base.ts` の `rpc` と `sendMessageToReceivers` (計 10 箇所)
- 無印 ` ``` `: `src/base.ts` の `on` / `stopAudioTrack` / `removeAudioTrack` / `stopVideoTrack` / `removeVideoTrack` / `replaceAudioTrack` / `replaceVideoTrack` / `disconnect` (8 箇所)

### `@example` が無い、または不足している公開メソッド

- `src/base.ts` の `ConnectionBase.sendMessage` は `@public` JSDoc も `@example` も無いが、`public` メソッドとして typedoc に出力される。利用者が DataChannel メッセージング (`Sora.connection(...).messaging(...)`) を扱う際の中核 API でありながら、ドキュメント側に呼び出し例が無い
- `src/base.ts` の `ConnectionBase.sendMessageToReceivers` の既存 `@example` は `const messaging = connection.messaging("sora", metadata, { ... })` から始まり、`connection` や `metadata` が例の中で定義されていない。`Sora.connection(...)` から始まる共通シーケンスに揃っていない
- `src/base.ts` の `ConnectionBase.on` の `@example` は `track` イベント 1 例だけ。`Callbacks` (`src/types.ts`) で定義されている 13 種の kind (`disconnect` / `push` / `track` / `removetrack` / `notify` / `switched` / `connected` / `log` / `timeout` / `timeline` / `signaling` / `message` / `datachannel`) のうち、複数の典型 kind に触れる例が欲しい
- `src/base.ts` の `ConnectionBase.disconnect` と `ConnectionBase.rpc` の `@example` は 1 行のみで、エラー時の挙動や前段の準備 (`connect()` 済みであること、`open` 状態の DataChannel が必要であること等) が読み取れない

## 設計方針

### 言語指定の統一

`src/base.ts` の `@example` ブロックのコードフェンスを ` ```typescript ` に揃える。typedoc はコードフェンスの言語指定からシンタックスハイライトを行うため、生成物の見た目が `src/sora.ts` 側と揃う。

### スニペットの粒度

- 各 `@example` は「`Sora.connection(...)` → role 選択 → 必要なら `on()` でコールバック設定 → `connect()`」までの一貫したシーケンスが追える粒度を基本とする
- メソッドカードに直接出る都合上、長すぎるとノイズになる。 1 つの `@example` ブロックあたり 5 〜 15 行を目安にする (`on()` / `rpc` は複数ブロックを並べるためメソッド全体では 15 行を超えるが、ブロック単位でこの目安に揃える)
- `await` / `async` を省略しない。`async` 関数内での実行を前提にすることを明示するため、`async function main() { ... }` 形式は避け、`await` を直接書くトップレベル風スニペットに統一する (利用者が試すときの摩擦を下げる)
- シグナリング URL は全て `wss://sora.example.com/signaling` に統一する (example.com はドキュメント用途に予約された実在しないドメイン)。既存の `ws://192.0.2.100:5000/signaling` (5 箇所) はこの形式へ置き換える。`192.0.2.x` (TEST-NET-1) は残さない
- `src/base.ts` の `sendMessageToReceivers` に既にある `@example` も、`Sora.connection(...)` から始まるこのシーケンスに揃える (宣言する `dataChannels` と DataChannel の open 待ちのコメントは残す)

### `on()` の `@example` 拡張

`on()` のメソッドカード本体には現状の 1 例 (`track`) を踏襲した形を残しつつ、`Callbacks` の代表的な kind を網羅する例を追加する。追加するのは `disconnect` / `notify` / `signaling` / `message` / `datachannel` の 5 kind で、典型ユースケースを 1 ブロックずつ並べる構成にする。複数の `@example` ブロックを並列に書ける typedoc 仕様を活用する。`message` / `datachannel` は `connection.messaging(...)` の `dataChannels` に `#` で始まるラベルを宣言した例にし、`disconnect` / `notify` / `signaling` は `sendrecv` の例にする。`notify` は他接続のイベントでも発火するため、自身の `connectionId` で判別することをコメントで示す。

### `sendMessage` の `@example` 追加

`sendMessage` は `connection.messaging(...)` の `options.dataChannels` に `#` で始まるラベルを宣言し、`await messaging.connect()` の後に DataChannel が open してから呼ぶ流れを例にする。`sendMessage` は `soraDataChannels[label]` を参照するため、ラベルを宣言しない例では DataChannel が存在せず例外になる。ラベルは `#` で始まる `#example` などとし、`message` が `Uint8Array` であることを示す。`header` に `receiver_connection_id_list` を宣言したラベルでは `sendMessage` が例外になるため、宣言しないラベルを使う例にする。

### `disconnect` の `@example` 拡張

`connect()` → 任意の処理 → `disconnect()` の流れに加え、`on("disconnect", ...)` コールバックでの最終的な終了通知が来ることに触れる短い例にする。

### `rpc` の `@example` 拡張

`rpc` は現状の 1 行 (`const result = await connection.rpc('2025.2.0/RequestSimulcastRid', { rid: 'r0' });`) をベースに、(1) 前提として `RPC DataChannel` が open であること、(2) レスポンス型が型引数で指定できること、(3) `notification: true` での片方向呼び出しの 3 例を `@example` ブロックとして分けて示す。現状の例のレシーバは `connection` だが、`connection` は `Sora.connection()` の戻り値 (SoraConnection) で `rpc` メソッドを持たない。`rpc` は `ConnectionBase` のメソッドのため、例では role 接続のインスタンス (例: `sendrecv`) をレシーバにする (`@throws` 相当の情報 (`RPC DataChannel is not available or not open`) は `@remarks` で補足する (本 issue は `@example` 中心だが、`rpc` だけ `@remarks` を最小限触る))。

### スコープ

- 対象は `@example` ブロックの新規追加・刷新と、コードフェンス言語指定の統一のみ
- `@deprecated` の `stopAudioTrack` / `stopVideoTrack` は、現行の `@example` を `removeAudioTrack` / `removeVideoTrack` への置き換えガイドとして最小限残す (深追いしない)
- API の挙動・シグネチャ・引数名・ファイル分割は変更しない
- `typedoc.json` / `TYPEDOC.md` は無編集 (`typedoc.json` は open の 0089 が `docs/` への移設を含めて変更予定、`TYPEDOC.md` は open の 0064 の範囲)

## 完了条件

- 対象 5 ファイル (`src/sora.ts` / `src/publisher.ts` / `src/subscriber.ts` / `src/messaging.ts` / `src/base.ts`) の `@example` が「設計方針」の粒度に揃っている (`sendMessageToReceivers` の既存例も `Sora.connection(...)` から始まる形に揃える。`@deprecated` の `stopAudioTrack` / `stopVideoTrack` だけは「スコープ」どおり置き換えガイドとして最小限のまま)
- 全 `@example` のコードフェンスが ` ```typescript ` に統一されている
- `sendMessage` に `@example` が追加され、`dataChannels` に `#` で始まるラベルを宣言して接続し、DataChannel が open してから `sendMessage("#example", ...)` を呼ぶ流れと、`message` が `Uint8Array` であることが読み取れる
- `on()` の `@example` が `Callbacks` の代表 kind (`disconnect` / `notify` / `signaling` / `message` / `datachannel`) を網羅する形で拡張されている
- `disconnect` / `rpc` の `@example` がシーケンスとエラー前提を読み取れる形に拡張されている
- `@example` 追加に伴い `tsc --noEmit` / `vp lint --type-aware` が通る
- `vp run doc` が実行可能な環境で実行し (現 develop は 0089 の typedoc / TypeScript 7 非互換のため実行不能)、`apidoc/interfaces/ConnectionBase.html` ("interfaces/" 配下。0063 の実測どおり `classes/` は生成されない) 等から各メソッドカードに展開された例が typedoc の HTML 上で崩れずに表示される
- typedoc のビルドが既存の警告数を増やさない (0089 解消後に確認する)

## 解決方法

### ファイル変更

- `src/base.ts` の `@example` ブロックを言語指定 `typescript` に揃え、`on` / `disconnect` / `sendMessage` / `rpc` の例を「設計方針」に沿って拡張する。`sendMessage` の例は `connection.messaging(...)` の `dataChannels` に `#` で始まるラベルを宣言して接続し、DataChannel が open してから `sendMessage("#example", ...)` を呼ぶ形にする。`sendMessageToReceivers` の既存例も `Sora.connection(...)` から始まる共通シーケンスに揃える。あわせて `removeAudioTrack` / `removeVideoTrack` / `replaceAudioTrack` / `replaceVideoTrack` の例も「スニペットの粒度」どおり `Sora.connection(...)` から始まるシーケンスに揃える (`@deprecated` の `stopAudioTrack` / `stopVideoTrack` は置き換えガイドとして最小限のまま)
- `src/sora.ts` / `src/publisher.ts` / `src/subscriber.ts` / `src/messaging.ts` の `@example` を「Sora.connection → role 選択 → on() でコールバック設定 → connect()」シーケンスに揃え、シグナリング URL を `wss://sora.example.com/signaling` に統一する (既存の `ws://192.0.2.100:5000/signaling` を置き換える)

### 検証

- `@example` の追加・変更後に `tsc --noEmit` / `vp lint --type-aware` が通ることを確認する
- `vp run doc` が実行可能な環境 (0089 で typedoc / TypeScript 7 非互換を解消後) で `vp install --frozen-lockfile` 後に `vp run doc` を実行し、`apidoc/` を再生成する
- `apidoc/interfaces/ConnectionBase.html` ("interfaces/". 0063 の実測どおり `classes/` は生成されない。`ConnectionBase` 等の公開クラスも `export type` 再 export のため interfaces/ 配下) 等から、各 `@example` がコードブロックとして崩れずに表示されること、`typescript` シンタックスハイライトが効いていることを目視確認する
- 配信中の `https://shiguredo.github.io/sora-js-sdk/` (0063 の検証で 200 を確認済み。次回 master へのマージ時に `deploy-apidoc.yml` 経由で更新される) でも同様に確認する

### 変更履歴

- `CHANGES.md` の `## develop` セクションに `### misc` の `[UPDATE]` として 1 行追加する (具体的な文面は実装時にコミット内容に合わせて確定)

## スコープ外 (本 issue では実装しない)

- `TYPEDOC.md` の表紙刷新 (0064 で扱う)
- `typedoc.json` の `intentionallyNotExported` の整理 (0065 は「`@internal` + `excludeInternal` では置換できない」と実測され、2026-09-16 にソース変更なしで closed 済み。現状維持のまま本 issue では触らない)
- `@param` / `@returns` / `@remarks` 等、`@example` 以外の TSDoc タグの整理 (`rpc` の `@remarks` 最小修正を除く)
- API シグネチャや引数名の変更

## 関連 issue

- **0063 (closed、2026-09-15)**: typedoc 生成物の GitHub Pages デプロイ。配信は稼働済みで、本 issue の `@example` は一般利用者の目に触れる
- **0064 (open)**: TYPEDOC.md を API ドキュメントの表紙として刷新する。編集ファイルは重ならない
- **0065 (closed、2026-09-16)**: `typedoc.json` の `intentionallyNotExported` を `@internal` + `excludeInternal: true` に置き換える作業。「typedoc 0.28.20 では置換不可」と実測され、ソース変更なしで closed 済み。編集ファイルは重ならない
- **0089 (open)**: `vp run doc` を TypeScript 7 で実行可能にする。本 issue の完了条件にある typedoc 生成物の目視確認の前提であり、0089 の解消後に検証する

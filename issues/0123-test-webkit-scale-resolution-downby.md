# WebKit で scaleResolutionDownBy を検証する E2E テストを追加する

- Created: 2026-10-26
- Completed: {YYYY-MM-DD}
- Branch: feature/test-webkit-scale-resolution-downby
- Polished: 2026-12-17
- Reporter: @miosakuma

## 目的

WebKit (Safari) の `scaleResolutionDownBy` による解像度制御を E2E で検証する。現状の WebKit のテストには `scaleResolutionDownBy` の検証が無い。Playwright 同梱の WebKit で `scaleResolutionDownBy` が送出解像度に反映されることを実測で確認し、継続的に検証できる状態にする。

## 現状

Playwright 1.63.0 同梱の WebKit 26.6 (macOS 27.0.1) で確認した結果は次のとおり。

現行の `package.json` は `@playwright/test` 1.65.1 で、同梱される WebKit は 27.2 に上がっている。WebKit 27.2 で `scaleResolutionDownBy` が送出解像度に反映されるかは未確認。

- `e2e-tests/tests/webkit.test.ts` のテストは次の 2 本のみで、`scaleResolutionDownBy` のテストは無い
  - `WebKit`: `sendrecv_webkit` を使った sendrecv。コーデックはランダム
  - `WebKit Authz simulcast_encodings ScaleResolutionDownTo`: VP8 を明示した `scaleResolutionDownTo` のテスト (`test.fail`)
- `e2e-tests/simulcast_sendonly_webkit` の fake media のソース解像度は 960x540
- WebKit の IDL には `scaleResolutionDownBy` が定義されている
- Playwright 1.63.0 同梱の WebKit 26.6 (macOS 27.0.1) で、Sora の既定 encodings (`scaleResolutionDownBy` 4 / 2 / 1) の場合に 960x540 のソースから r0 = 240x135、r1 = 480x270、r2 = 960x540 が送出されることを確認済み
- 0118 の検証結果では、Playwright の WebKit は独自の既定スケーリングで r0 = 240x135、r1 = 480x270 を送出する。この値は Sora の既定 encodings (4 / 2 / 1) と同じになるため、4 / 2 / 1 を指定するだけでは `scaleResolutionDownBy` の効果を独自の既定スケーリングと区別できない

## 設計方針

- `e2e-tests/simulcast_sendonly_webkit` (fake media、ソース 960x540) を使う
  - 1280x720 は使わない。E2E テストの負荷を抑えるため
- `simulcast_encodings` は全 rid active にし、`scaleResolutionDownBy` を Sora の既定 encodings (4 / 2 / 1) と異なる値にする
  - 例えば r0 = 3、r1 = 2、r2 = 1 にして、960x540 のソースから r0 = 320、r1 = 480、r2 = 960 を期待する。Sora の既定値と同じ 4 / 2 / 1 では WebKit の独自の既定スケーリングと同じ解像度になり、`scaleResolutionDownBy` が適用されない場合と区別できないため
  - `scalabilityMode: "L1T1"` も Sora の authz スキーマに合わせて指定する
  - 実装時に Sora の authz スキーマで受理される倍率と、Playwright 同梱の WebKit が送出する解像度を実測して確定する
- VP8 を明示する (WebKit は VP9 / AV1 では simulcast のレイヤーが 1 本になるため)
- `video_bit_rate` は 1500 を明示する (WebKit で r0 / r1 / r2 が送出されることを確認済み)
- r0 / r1 / r2 の outbound-rtp について、`frameWidth` のみを assert する
  - 実測で確定した期待値と完全一致で確認する (例: r0 = 3、r1 = 2、r2 = 1 の場合、r0 = 320、r1 = 480、r2 = 960)
  - `frameHeight` はエンコーダのアラインメントで変動するため確認しない
  - `bytesSent` / `packetsSent` が 0 より大きいことも確認する
- テスト名は `WebKit Authz simulcast_encodings ScaleResolutionDownBy` のように、`scaleResolutionDownBy` を検証するテストであることが分かる名前にする
- 既存テストと同様に `test.skip(shouldSkipWebKitTest(test.info().project.name), "WebKit かつ macOS でのみテストを行う")` を付ける。`e2e-test.yml` は Chromium / Google Chrome でも `webkit.test.ts` を実行するため、WebKit 以外のプロジェクトでは skip する
- 実装時に `@playwright/test` 同梱の WebKit で `scaleResolutionDownBy` の倍率ごとの送出解像度、r0 / r1 / r2 が送出されること、待ち時間を実測し、期待値と `test.fail` の有無を確定する (現時点は `@playwright/test` 1.65.1 同梱の WebKit 27.2)
  - 実測で `scaleResolutionDownBy` が反映される場合は `test.fail` を付けずに pass するテストとして追加する
  - 実測で反映されない場合は `test.fail` にし、WebKit が対応したら suite が fail して検知できる状態にする。あわせて本 issue の前提を見直す
- `e2e-test-webkit.yml` は `e2e-tests/tests/webkit.test.ts` を実行するため、追加したテストは CI で実行される
- `CHANGES.md` の `## develop` の `### misc` に `[ADD]` エントリを担当者行 (`- @miosakuma`) 付きで追記する

## 完了条件

- 実装時に `@playwright/test` 同梱の WebKit で `scaleResolutionDownBy` の倍率ごとの送出解像度、r0 / r1 / r2 が送出されること、待ち時間を実測し、期待値と `test.fail` の有無を確定している (現時点は `@playwright/test` 1.65.1 同梱の WebKit 27.2)
- WebKit で `scaleResolutionDownBy` のテストが追加され、期待どおりの結果で suite が pass する
  - `simulcast_encodings` の `scaleResolutionDownBy` に Sora の既定 encodings (4 / 2 / 1) とは異なる値を指定している
  - r0 / r1 / r2 の outbound-rtp の `frameWidth` を実測で確定した期待値と完全一致で assert している
  - `bytesSent` / `packetsSent` が 0 より大きいことを assert している
- 追加したテストは WebKit プロジェクトでのみ実行され、他のプロジェクトでは `test.skip` される
- 既存の WebKit テスト (`WebKit`, `WebKit Authz simulcast_encodings ScaleResolutionDownTo`) が退行なく動作する
- `vp check` / `vp test run` が pass する
- `CHANGES.md` の `## develop` の `### misc` に `[ADD]` エントリを担当者行付きで追記する

## 関連 issue

- open 0121: WebKit で VP9 / AV1 の simulcast を検証する E2E テストを追加する。`e2e-tests/tests/webkit.test.ts` にテストを追加する別 issue
- open 0122: WebKit で AV1 の非 simulcast (sendrecv) を検証する E2E テストを追加する。`e2e-tests/tests/webkit.test.ts` にテストを追加する別 issue
- closed 0118: WebKit の simulcast_encodings テストが Sora の authz スキーマに違反した値を使っていた。0118 の検証結果で、Playwright の WebKit は独自の既定スケーリングで r0 = 240x135、r1 = 480x270 を送出することが分かっている。本 issue はこの既定スケーリングと区別できるよう、Sora の既定値 (4 / 2 / 1) とは異なる倍率を指定する
- closed 0116: Firefox のコーデックと simulcast encodings を確認する E2E テスト。`e2e-tests/tests/firefox.test.ts` の `Firefox simulcast scaleResolutionDownBy` テストと同じ形式にする

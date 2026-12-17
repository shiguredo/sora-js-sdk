# adaptivePtime を SDK オプションで音声トラックに適用する

- Created: 2026-09-10
- Completed: {YYYY-MM-DD}
- Branch: feature/add-adaptive-ptime
- Polished: 2026-12-17

## 目的

音声送信の adaptivePtime（適応的パケット化時間）を SDK の設定で有効化できるようにする。

adaptivePtime は W3C の WebRTC Extensions 仕様（https://w3c.github.io/webrtc-extensions/ の「RTCRtpEncodingParameters extensions」節）で `RTCRtpEncodingParameters` の拡張メンバとして定義されている音声向けパラメータで、音声のパケット化時間（フレーム長）をネットワーク状況に応じて動的に変更できるようにする。ブラウザでは音声トラックにのみ効果があり、サイマルキャストの有無に関係なく、SDK の設定で音声トラックに適用できるようにする。

注意点として、この拡張は webrtc-pc（W3C Recommendation）には含まれておらず、WebRTC Extensions の editor's draft にのみ存在する。実装は Chromium のみである。なお、WebRTC Extensions で at-risk とされているのは `RTCRtpEncodingParameters` の `ptime`（webrtc-pc からこの仕様へ移されたため at-risk）であり、`adaptivePtime` 自体が at-risk というわけではない。ただし仕様全体が editor's draft であるため、将来変更される可能性がある。

## 現状

- `src/types.ts` の `ConnectionOptions` に adaptivePtime を設定する項目がない
- `src/base.ts` は offer の `encodings`（サイマルキャスト用の video encodings）を `this.encodings` に保持し、simulcast 時に `createAnswer()` から `setSenderParameters(videoTransceiver, this.encodings)` を呼んで video sender にそのまま設定している
- `encodings` の型は audio / video で共通の `RTCRtpEncodingParameters[]` のため、仮に `adaptivePtime` が含まれていても video sender に設定されるだけで、audio では実効しない
- `getAudioTransceiver()` が既にあり、audio transceiver を取得できる

## 設計方針

- `ConnectionOptions` に `adaptivePtime?: boolean` を追加する。デフォルトは false とし、後方互換を維持する
- `adaptivePtime` が true の場合、`createAnswer()` 内の `pc.setLocalDescription(sessionDescription)` 完了後（`sendAnswer()` 前）に、`getAudioTransceiver()` の sender の `getParameters()` の各 encoding に `adaptivePtime = true` を設定して `setParameters()` する。video sender への適用と同じく `await` する
  - simulcast の早期 return 経路と非 simulcast 経路の両方で、`pc.setLocalDescription(sessionDescription)` の後に実行する
  - `pc.setRemoteDescription()` 後 `pc.createAnswer()` 前は `getParameters().encodings` が空になる。`src/publisher.ts` の `ConnectionPublisher.multiStream()` は `setRemoteDescription()` → `pc.addTrack()` → `createAnswer()` の順に呼び、remote offer で作られた audio transceiver を `pc.addTrack()` が再利用する。audio sender は `setLocalDescription()` で送信ストリームが作られるまで encodings が空のまま（video と異なりデフォルトの encoding が補われない）なので、`setParameters()` の適用は `setLocalDescription()` 後に行う
- 適用するのは audio sender に track が関連付けられている場合のみとする。判定には `getParameters().encodings` の空・非空ではなく `transceiver.sender.track !== null` を使う。track が無い場合（recvonly のみの接続など、`getAudioTransceiver()` の sender に track が無い場合）は何もせず、エラーにもしない。`encodings` が空の場合も `setParameters()` を呼ばず何もしない
- video sender には従来どおり offer の `encodings` をそのまま適用し、`adaptivePtime` の設定は audio sender にのみ行う（video へは波及させない）
- simulcast が無効でも、audio transceiver と送信 track があれば適用する。audio transceiver が無い場合、または送信 track が無い場合は何もしない
- `adaptivePtime` を指定しない場合は従来どおりの挙動にする
- `RTCRtpEncodingParameters` の標準型（lib.dom.d.ts）には `adaptivePtime` が存在しないため、型拡張（interface merging で `adaptivePtime?: boolean` を追加）を行うか、型付きの安全なキャストで扱う。`any` は使わない。e2e テストから `adaptivePtime` を参照する箇所でも同じ型拡張またはキャストを用いる
- 実装時には AGENTS.md の規約に従い、WebRTC Extensions の仕様名・節番号（「RTCRtpEncodingParameters extensions」節）と、editor's draft であり将来変更される可能性がある旨をコードコメントに明記する。あわせて、仕様上 `adaptivePtime` を true にする場合は `ptime` を設定してはならない（設定すると `InvalidModificationError`）という制約をコメントに残す
- なお `audioOpusParamsPtime` / `audioOpusParamsMinptime` は `src/utils.ts` の `createSignalingMessage()` で Sora シグナリングの `audio.opus_params` として送られる設定であり、`RTCRtpEncodingParameters` とは無関係であるため、上記の `ptime` 制約には抵触しない。加えて、現状の TypeScript（lib.dom.d.ts）と Chromium の IDL には `RTCRtpEncodingParameters.ptime` が存在しないため、SDK からこの制約に抵触する設定はできない
- `CHANGES.md` の `## develop`（`### misc` ではなく直下）に担当者の行（`- @ユーザー名`）を含む `[ADD]` エントリを追記する

## 完了条件

- 音声送信がある接続（sendonly / sendrecv）で `adaptivePtime: true` を指定すると audio sender の encoding の `adaptivePtime` が true になること
- 音声送信が無い接続（recvonly など）では `adaptivePtime: true` を指定しても何も設定されず、接続がエラーにならないこと
- video sender の encoding の `adaptivePtime` が true にならないこと（未設定のデフォルト false のまま）
- `adaptivePtime` を指定しない場合は従来どおりの挙動になること
- `CHANGES.md` の `## develop` に担当者の行を含む `[ADD]` が追記されていること

## テスト方針

- 実際の `RTCRtpSender.getParameters()` を利用して適用結果を検証するため、実ブラウザが必要。モック・スタブは利用しないため、e2e-tests（Playwright + Chromium）で検証する
- `adaptivePtime` を true にした場合と未指定の場合で、audio sender の `RTCRtpParameters.encodings[].adaptivePtime` が変わることをテストで確認する
- `adaptivePtime` は実装が Chromium のみのため、未対応ブラウザでは無視されることを前提とし、Firefox / WebKit のテストには組み込まない

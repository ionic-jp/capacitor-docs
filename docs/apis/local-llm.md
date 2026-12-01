---
title: Local LLM Capacitor Plugin API
description: iOS と Android の端末上で LLM を実行するための Capacitor プラグインです。テキスト生成、画像生成、セッション管理に対応しています。
custom_edit_url: https://github.com/ionic-team/capacitor-local-llm/blob/next/README.md
editApiUrl: https://github.com/ionic-team/capacitor-local-llm/blob/next/src/definitions.ts
sidebar_label: Local LLM 🧪
---

# @capacitor/local-llm

> [!WARNING]  
> CapacitorLABS の実験的なプロジェクトです。サポートは提供していません。問題があれば Issue を作成してください。

iOS では Apple Intelligence（Foundation Models）、Android では Gemini Nano を使い、大規模言語モデルを端末上で実行します。ネットワークリクエストも API キーも不要で、データが端末の外に送られることはありません。

> **Note:** オンデバイス LLM の実行には対応するハードウェアが必要です。Android エミュレーターには対応していません。iOS シミュレーターは、ホスト側のデバイスが Apple Intelligence に対応し、有効になっていれば使用できます。

## Install

```bash
npm install @capacitor/local-llm
npx cap sync
```

## 動作要件

| Platform | Minimum OS | Notes |
|----------|------------|-------|
| iOS | **15** | 画像生成には iOS 18.4+、テキスト生成（Foundation Models / Apple Intelligence）には iOS 26+ が必要です。 |
| Android | **9 (API 28)** | ML Kit 経由で Gemini Nano を使用するには、オンデバイス AI に対応した端末（Pixel 9+ など）が必要です。 |

## iOS の設定

追加の設定は不要です。対応端末で Apple Intelligence が有効になっていれば、システムフレームワークの Foundation Models と Image Playground を利用できます。

プロンプトを送る前に、実行時に [`systemAvailability()`](#systemavailability) を呼び出してモデルの準備ができているか確認してください。

iOS 18 以下では、テキスト生成モデルに対して `systemAvailability()` は `'unavailable'` を返します。その状態で `prompt()` や `warmup()` を呼び出すと、Promise はエラーで reject されます。`generateImage()` による画像生成は iOS 18.4+ で利用できます。

## Android の設定

このプラグインに必要な Android SDK の最小バージョンは 28 で、Capacitor の最小バージョン（24）より高いため、アプリの `android/variables.gradle` を変更してください。

```gradle
ext {
    minSdkVersion = 28
}
```

Gemini Nano は Google Play 開発者サービスを通じて配信されます。アプリには同梱されないため、使用前に端末にダウンロードする必要があります。

### 利用状況の確認とダウンロード

[`systemAvailability()`](#systemavailability) で現在の状態を確認します。`downloadable` の場合は [`download()`](#download) でダウンロードを開始し、`available` になるまで `systemAvailability()` で定期的に確認してください。

```typescript
import { LocalLLM } from '@capacitor/local-llm';

const { status } = await LocalLLM.systemAvailability();

if (status === 'downloadable') {
  await LocalLLM.download();
  // Poll systemAvailability() until status === 'available'
  // Alternatively, use addListener('systemAvailabilityChange', {}) to get notified of status updates
}
```

## プラットフォームごとの制限

### iOS

- **テキスト生成には iOS 26 と Apple Intelligence が必要です。** iOS 18 以下では `systemAvailability()` が `'unavailable'` を返し、`prompt()` と `warmup()` は失敗します。Apple Intelligence を利用できるのは、iPhone 15 Pro 以降の一部の iPhone と一部の iPad です。[対応機種の詳細](https://www.apple.com/apple-intelligence/)を参照してください。
- **iOS では `download()` を使用できません。** モデルは OS が管理します。使用できる状態かどうかは `systemAvailability()` で確認してください。
- **コンテキストの上限は 4096 トークンです。** システム指示、会話履歴、現在のプロンプトを合わせた長さに適用されます。

### Android

- **`maximumOutputTokens` の範囲は 1〜256 です。** ML Kit API は、この範囲を超える値を上限または下限に補正します。
- **複数ターンの会話履歴はメモリ上で管理します。** 各プロンプトに会話履歴を組み込む方式で、ネイティブのセッション API は使用しません。アプリの再起動後に履歴は引き継がれません。
- **Android では `warmup()` の `sessionId` と `promptPrefix` は無視されます。** モデル全体がウォームアップの対象です。
- **Android 9+ でも Gemini Nano に対応していない端末があります。** 対応するオンデバイス AI チップを搭載した端末（Pixel 9 以降など）が必要です。[対応端末の詳細](https://developers.google.com/ml-kit/genai#device-support)を参照してください。
- **アプリがバックグラウンドにある間はオンデバイスモデルを利用できません。** この間に推論をリクエストすると失敗します。
- **AICore はアプリごとに推論の利用量を制限します。** 短時間にリクエストが集中すると `BUSY` エラーが返るため、再試行時には指数バックオフを検討してください。1 日あたりの上限など、より長い期間の制限を超えると `PER_APP_BATTERY_USE_QUOTA_EXCEEDED` が返ることがあります。

## Usage

### 基本的なプロンプト

```typescript
import { LocalLLM } from '@capacitor/local-llm';

const { text } = await LocalLLM.prompt({
  prompt: 'Summarize the theory of relativity in one paragraph.',
});

console.log(text);
```

### 複数ターンの会話

複数のプロンプトで会話の文脈を引き継ぐには、同じ `sessionId` を指定します。

```typescript
import { LocalLLM } from '@capacitor/local-llm';

const sessionId = 'my-chat-session';

await LocalLLM.prompt({
  sessionId,
  instructions: 'You are a helpful assistant.',
  prompt: 'What is the capital of France?',
});

const { text } = await LocalLLM.prompt({
  sessionId,
  prompt: 'What is the population of that city?',
});

// Clean up when done
await LocalLLM.endSession({ sessionId });
```

### ウォームアップで初回応答を速くする

```typescript
import { LocalLLM } from '@capacitor/local-llm';

// Pre-initialize the model before the user starts typing
await LocalLLM.warmup({
  sessionId: 'my-session',
  promptPrefix: 'You are a customer support agent for Acme Corp.',
});
```

### 画像生成（iOS のみ）

```typescript
import { LocalLLM } from '@capacitor/local-llm';

const { pngBase64Images } = await LocalLLM.generateImage({
  prompt: 'A serene mountain lake at sunrise, photorealistic',
  count: 2,
});

// Use directly in an <img> tag
const src = `data:image/png;base64,${pngBase64Images[0]}`;
```

## エラー処理

プラグインの各メソッドは失敗時に `LocalLLMException` をスローします。これは `Error` を拡張し、プログラムで判別できる `LocalLLMErrorCode` 型の `code` プロパティを追加したものです。

```typescript
import { LocalLLM, LocalLLMException } from '@capacitor/local-llm';

try {
  await LocalLLM.prompt({ prompt: 'Hello' });
} catch (err) {
  if (err instanceof LocalLLMException) {
    console.log(err.code);    // e.g. 'LOCAL_LLM_NOT_ENABLED'
    console.log(err.message); // human-readable description
  }
}
```

### `LocalLLMErrorCode`

| Code | Description |
|------|-------------|
| `LOCAL_LLM_UNSUPPORTED_PLATFORM` | 端末の OS バージョンまたはハードウェアがオンデバイス LLM に対応していません。 |
| `LOCAL_LLM_NOT_ENABLED` | 端末はオンデバイス AI 機能（Apple Intelligence など）に対応していますが、ユーザーが有効にしていません。 |
| `LOCAL_LLM_NOT_READY` | モデルは端末にありますが、ダウンロード中または初期化中です。 |
| `LOCAL_LLM_UNAVAILABLE` | 上記以外の理由でモデルを利用できません。 |
| `LOCAL_LLM_RESPONSE_IN_PROGRESS` | 応答を生成中のセッションにプロンプトが送られました。 |
| `LOCAL_LLM_NOT_INITIALIZED` | プラグインが初期化されていません。通常の利用では発生しません。 |
| `LOCAL_LLM_MISSING_PARAMETER` | 必須の引数（`sessionId`、`prompt` など）が指定されていません。 |
| `LOCAL_LLM_WEB_NOT_SUPPORTED` | メソッドを呼び出した Web プラットフォームはサポート対象外です。 |
| `LOCAL_LLM_IMAGE_GENERATION_FAILED` | 画像生成に失敗しました（利用可能な生成スタイルがない場合など）。 |
| `LOCAL_LLM_UNKNOWN_ERROR` | プラットフォームの SDK で予期しないエラーが発生しました。詳しくは `err.message` を確認してください。 |

## API

<docgen-index>

* [`systemAvailability()`](#systemavailability)
* [`download()`](#download)
* [`prompt(...)`](#prompt)
* [`endSession(...)`](#endsession)
* [`generateImage(...)`](#generateimage)
* [`warmup(...)`](#warmup)
* [`addListener('systemAvailabilityChange', ...)`](#addlistenersystemavailabilitychange-)
* [`removeAllListeners()`](#removealllisteners)
* [Interfaces](#interfaces)
* [Type Aliases](#type-aliases)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

オンデバイス LLM を操作するためのプラグインの主要インターフェースです。

### systemAvailability()

```typescript
systemAvailability() => Promise<SystemAvailabilityResponse>
```

オンデバイス LLM の利用状況を確認します。

このメソッドを使うと、LLM をすぐに使用できるか、
ダウンロードが必要か、その端末では利用できないかを判別できます。

**Returns:** <code>Promise&lt;<a href="#systemavailabilityresponse">SystemAvailabilityResponse</a>&gt;</code>

**Since:** 1.0.0

--------------------


### download()

```typescript
download() => Promise<void>
```

オンデバイス LLM のモデルをダウンロードします。

端末にモデルがない場合に、ダウンロードを開始します。
このメソッドは Android でのみ利用できます。

**Since:** 1.0.0

--------------------


### prompt(...)

```typescript
prompt(options: PromptOptions) => Promise<PromptResponse>
```

オンデバイス LLM にプロンプトを送り、応答を受け取ります。

複数のプロンプトで会話の文脈を引き継ぐには、
必要に応じて sessionId を指定してください。

| Param         | Type                                                    | Description                                                               |
| ------------- | ------------------------------------------------------- | ------------------------------------------------------------------------- |
| **`options`** | <code><a href="#promptoptions">PromptOptions</a></code> | - プロンプトのテキストと任意の設定。 |

**Returns:** <code>Promise&lt;<a href="#promptresponse">PromptResponse</a>&gt;</code>

**Since:** 1.0.0

--------------------


### endSession(...)

```typescript
endSession(options: EndSessionOptions) => Promise<void>
```

アクティブな LLM セッションを終了します。

会話セッションが不要になったら、このメソッドでリソースを解放してください。
メモリを適切に管理し、リソースリークを防げます。

| Param         | Type                                                            | Description                                   |
| ------------- | --------------------------------------------------------------- | --------------------------------------------- |
| **`options`** | <code><a href="#endsessionoptions">EndSessionOptions</a></code> | - 終了するセッションの sessionId を含むオプション。 |

**Since:** 1.0.0

--------------------


### generateImage(...)

```typescript
generateImage(options: GenerateImageOptions) => Promise<GenerateImageResponse>
```

オンデバイス LLM を使い、テキストのプロンプトから画像を生成します。

生成したい画像をテキストで説明します。必要に応じて
参考画像を指定すると、生成結果に反映できます。生成された画像は
Base64 エンコードされた PNG 文字列の配列として返されます。

| Param         | Type                                                                  | Description                                                                               |
| ------------- | --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#generateimageoptions">GenerateImageOptions</a></code> | - プロンプト、任意の参考画像、生成枚数などのオプション。 |

**Returns:** <code>Promise&lt;<a href="#generateimageresponse">GenerateImageResponse</a>&gt;</code>

**Since:** 1.0.0

--------------------


### warmup(...)

```typescript
warmup(options: WarmupOptions) => Promise<void>
```

オンデバイス LLM をウォームアップし、初回応答を速くします。

プロンプトの先頭部分を使って LLM を事前に初期化すると、
実際に最初のプロンプトを送ったときの待ち時間を短縮できます。
送信するプロンプトの種類があらかじめわかっている場合に便利です。

| Param         | Type                                                    | Description                                      |
| ------------- | ------------------------------------------------------- | ------------------------------------------------ |
| **`options`** | <code><a href="#warmupoptions">WarmupOptions</a></code> | - ウォームアップに使うプロンプトの先頭部分を含むオプション。 |

**Since:** 1.0.0

--------------------


### addListener('systemAvailabilityChange', ...)

```typescript
addListener(eventName: 'systemAvailabilityChange', listenerFunc: SystemAvailabilityChangeListener) => Promise<PluginListenerHandle>
```

オンデバイス LLM の利用状況が変わるたびに呼び出されるリスナーを登録します。

状態が変わると、新しい利用状況がリスナーに渡されます。ポーリングは
最初のリスナーを登録すると始まり、すべてのリスナーを
`removeAllListeners()` で削除すると停止します。

| Param              | Type                                                                                          | Description                                                            |
| ------------------ | --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **`eventName`**    | <code>'systemAvailabilityChange'</code>                                                       | - 監視するイベント名。                                         |
| **`listenerFunc`** | <code><a href="#systemavailabilitychangelistener">SystemAvailabilityChangeListener</a></code> | - 状態が変わるたびに新しい利用状況を受け取るコールバック。 |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

**Since:** 1.0.0

--------------------


### removeAllListeners()

```typescript
removeAllListeners() => Promise<void>
```

--------------------


### Interfaces


#### SystemAvailabilityResponse

オンデバイス LLM の利用状況を含むレスポンス。

| Prop         | Type                                                        | Description                                 | Since |
| ------------ | ----------------------------------------------------------- | ------------------------------------------- | ----- |
| **`status`** | <code><a href="#llmavailability">LLMAvailability</a></code> | LLM の現在の利用状況。 | 1.0.0 |


#### PromptResponse

プロンプトを処理した LLM からの応答。

| Prop       | Type                | Description                             | Since |
| ---------- | ------------------- | --------------------------------------- | ----- |
| **`text`** | <code>string</code> | LLM が生成した応答テキスト。 | 1.0.0 |


#### PromptOptions

LLM にプロンプトを送る際のオプション。

| Prop               | Type                                              | Description                                                                                                                                                                                       | Since |
| ------------------ | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| **`sessionId`**    | <code>string</code>                               | 会話の文脈を引き継ぐための任意のセッション ID。複数のプロンプトに同じ sessionId を指定すると文脈が維持されます。省略すると、各プロンプトは独立して処理されます。 | 1.0.0 |
| **`instructions`** | <code>string</code>                               | LLM の応答の役割、口調、制約などを指定するシステム指示。                                                                    | 1.0.0 |
| **`options`**      | <code><a href="#llmoptions">LLMOptions</a></code> | LLM の推論動作を制御するオプション。                                                                                                                                     | 1.0.0 |
| **`prompt`**       | <code>string</code>                               | LLM に送るプロンプトのテキスト。                                                                                                                                                               | 1.0.0 |


#### LLMOptions

LLM の推論動作を制御するオプション。

| Prop                      | Type                | Description                                                                                                                                                          | Since |
| ------------------------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| **`temperature`**         | <code>number</code> | モデルの出力のランダム性を調整します。値を高くすると（例: 0.8）出力のばらつきが大きくなり、低くすると（例: 0.2）出力が安定します。 | 1.0.0 |
| **`maximumOutputTokens`** | <code>number</code> | 応答で生成するトークン数の上限。Android では 1〜256 の範囲で指定します。                                                                | 1.0.0 |


#### EndSessionOptions

アクティブな LLM セッションを終了する際のオプション。

| Prop            | Type                | Description                                                                                            | Since |
| --------------- | ------------------- | ------------------------------------------------------------------------------------------------------ | ----- |
| **`sessionId`** | <code>string</code> | 終了するセッションの ID。それまでの prompt() 呼び出しで使った sessionId と同じ値を指定します。 | 1.0.0 |


#### GenerateImageResponse

生成した画像データを含むレスポンス。

| Prop                  | Type                  | Description                                                                                                                                                                          | Since |
| --------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----- |
| **`pngBase64Images`** | <code>string[]</code> | 生成した画像を Base64 エンコードした PNG 文字列の配列。各文字列にはデータ URI のプレフィックスが含まれません。img タグで使う場合は、先頭に 'data:image/png;base64,' を付けます。 | 1.0.0 |


#### GenerateImageOptions

テキストのプロンプトから画像を生成する際のオプション。

| Prop               | Type                  | Description                                                                                                                                                                                                                                                                                              | Default        | Since |
| ------------------ | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ----- |
| **`prompt`**       | <code>string</code>   | 生成したい画像を説明するテキスト。                                                                                                                                                                                                                                                        |                | 1.0.0 |
| **`promptImages`** | <code>string[]</code> | 生成結果に反映させる参考画像の配列（任意）。Base64 エンコードした画像の文字列を指定します。データ URI のプレフィックスは省略できます。テキストと参考画像を組み合わせることで、生成する画像をより細かく指定できます。 |                | 1.0.0 |
| **`count`**        | <code>number</code>   | 生成する画像のバリエーション数。省略時は 1 です。                                                                                                                                                                                                                              | <code>1</code> | 1.0.0 |


#### WarmupOptions

オンデバイス LLM をウォームアップする際のオプション。

| Prop               | Type                | Description                                                                                                                                                         | Since |
| ------------------ | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| **`sessionId`**    | <code>string</code> | ウォームアップするセッションの ID。後続のプロンプトでもこの ID を指定すると、ウォームアップ済みのセッションを利用できます。  | 1.0.0 |
| **`promptPrefix`** | <code>string</code> | ウォームアップに使うプロンプトの先頭部分。このテキストでモデルを事前に初期化すると、似た書き出しのプロンプトに対して応答が速くなります。 | 1.0.0 |


#### PluginListenerHandle

| Prop         | Type                                      |
| ------------ | ----------------------------------------- |
| **`remove`** | <code>() =&gt; Promise&lt;void&gt;</code> |


### Type Aliases


#### LLMAvailability

オンデバイス LLM の利用状況。

<code>'available' | 'unavailable' | 'notready' | 'downloadable'</code>


#### SystemAvailabilityChangeListener

オンデバイス LLM の利用状況が変わると呼び出されるコールバック。

<code>(response: <a href="#systemavailabilityresponse">SystemAvailabilityResponse</a>): void</code>

</docgen-api>
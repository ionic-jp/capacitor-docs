---
title: Privacy Screen Capacitor Plugin API
description: Privacy Screen プラグインは、アプリの切り替え画面やアプリを離れる際に機密情報が表示されるのを防ぎます。
custom_edit_url: https://github.com/ionic-team/capacitor-privacy-screen/blob/next/README.md
editApiUrl: https://github.com/ionic-team/capacitor-privacy-screen/blob/next/src/definitions.ts
sidebar_label: Privacy Screen
---

# @capacitor/privacy-screen

Privacy Screen プラグインは、アプリの切り替え画面やアプリを離れる際に機密情報が表示されるのを防ぎます。

> **Note:** このプラグインは Android と iOS にのみ対応しています。Web では利用できません。

## Install

```bash
npm install @capacitor/privacy-screen
npx cap sync
```

### プラットフォームごとの注意点

#### Android

##### FLAG_SECURE の動作
プライバシー画面を有効にすると、プラグインは Android の [`FLAG_SECURE`](https://developer.android.com/reference/android/view/WindowManager.LayoutParams#FLAG_SECURE) フラグをウィンドウに設定し、次のように画面の内容を保護します。

- **スクリーンショットと画面録画**: ユーザーがアプリの画面を撮影・録画できなくなります。
- **アプリの切り替え画面**: 最近使ったアプリの一覧では、FLAG_SECURE により、黒い画面か、フラグが設定される直前のフレーム（通常は空白）が表示されます。
- **安全でないディスプレイへの表示**: テレビやプロジェクター、信頼されていない機器への画面ミラーリングなど、安全でない出力先にウィンドウの内容が表示されるのを防ぎます。
- **ライブプレビュー**: ジェスチャーナビゲーションの使用時やライブプレビューの一部が数分間残る場合など、FLAG_SECURE だけでは内容を完全に保護できないときは、一時的にプライバシー画面を重ねます。デフォルトではスプラッシュ画面を表示し、`dimBackground` を指定すると背景を暗くできます。

##### ナビゲーション方法による違い
プライバシー画面の動作は、ユーザーがアプリを離れるときの操作によって異なります。
- **最近使ったアプリを開くボタンやジェスチャー**: アプリの切り替え画面では、設定したとおりにプライバシーダイアログが表示されます。
- **ホームボタン**: FLAG_SECURE により、アプリの切り替え画面に表示されるスナップショットの内容が保護されます。
- **Activity がバックグラウンドに移る場合**: 生体認証のプロンプトを表示するときなどの動作は、`privacyModeOnActivityHidden` で個別に設定できます。

## Usage

### 基本的な使い方

```typescript
import { PrivacyScreen } from '@capacitor/privacy-screen';

// Enable privacy screen with default settings
await PrivacyScreen.enable();

// Enable with platform-specific configuration
await PrivacyScreen.enable({
  android: {
    dimBackground: true,
    privacyModeOnActivityHidden: 'splash'
  },
  ios: {
    blurEffect: 'dark'
  }
});

// Disable privacy screen
await PrivacyScreen.disable();

// Check if privacy screen is enabled
const { enabled } = await PrivacyScreen.isEnabled();
```

### 画面ごとに保護する

特定の画面だけを保護するには、その画面を開いたときに `enable()` を、離れるときに `disable()` を呼び出します。戻る操作を含め、画面が切り替わるたびに適切なメソッドを呼び出してください。

```typescript
import { PrivacyScreen } from '@capacitor/privacy-screen';

// Enable privacy screen when navigating to a secure screen
async function navigateToSecureScreen() {
  await PrivacyScreen.enable({
    android: { dimBackground: true },
    ios: { blurEffect: 'dark' }
  });
  // Navigate to your secure screen
}

// Disable when navigating to a non-secure screen
async function navigateToPublicScreen() {
  await PrivacyScreen.disable();
  // Navigate to your public screen
}
```

## API

<docgen-index>

* [`enable(...)`](#enable)
* [`disable()`](#disable)
* [`isEnabled()`](#isenabled)
* [Interfaces](#interfaces)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### enable(...)

```typescript
enable(config?: PrivacyScreenConfig | undefined) => Promise<{ success: boolean; }>
```

プライバシー画面による保護を有効にします。

| Param        | Type                                                                | Description                                           |
| ------------ | ------------------------------------------------------------------- | ----------------------------------------------------- |
| **`config`** | <code><a href="#privacyscreenconfig">PrivacyScreenConfig</a></code> | プラットフォームごとの動作を指定する設定（任意）。 |

**Returns:** <code>Promise&lt;{ success: boolean; }&gt;</code>

--------------------


### disable()

```typescript
disable() => Promise<{ success: boolean; }>
```

プライバシー画面による保護を無効にします。

**Returns:** <code>Promise&lt;{ success: boolean; }&gt;</code>

--------------------


### isEnabled()

```typescript
isEnabled() => Promise<{ enabled: boolean; }>
```

プライバシー画面が現在有効かどうかを確認します。

**Returns:** <code>Promise&lt;{ enabled: boolean; }&gt;</code>

--------------------


### Interfaces


#### PrivacyScreenConfig

| Prop          | Type                                                                                                                               |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **`android`** | <code>{ dimBackground?: boolean; preventScreenshots?: boolean; privacyModeOnActivityHidden?: 'none' \| 'dim' \| 'splash'; }</code> |
| **`ios`**     | <code>{ blurEffect?: 'none' \| 'light' \| 'dark'; }</code>                                                                         |

</docgen-api>
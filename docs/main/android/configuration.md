---
title: Androidの構成
sidebar_label: 構成
description: Androidの構成
contributors:
  - mlynch
  - jcesarmobile
slug: /android/configuration
---

# Android を設定する

## `AndroidManifest.xml` の設定

Android アプリは、パーミッションやデバイスの機能などの設定を、 `android/app/src/main/AndroidManifest.xml` にある `AndroidManifest.xml` というファイルで管理しています。

> `AndroidManifest.xml`は、`android/app/src/main/res/values`ディレクトリ内の`styles.xml`や`strings.xml`などの追加ファイルを、`@style`や`@string`を介して参照することができます。[Android リソースについてもっと読む](https://developer.android.com/guide/topics/resources/available-resources)。

この記事では、アプリに必要な基本的な修正について説明しています。もっと詳しく知りたい方は [Android Manifest docs](https://developer.android.com/guide/topics/manifest/manifest-intro.html)をお読みください。

## パッケージ ID の変更

アプリのパッケージ ID（Android では**アプリケーション ID**）を変更するには、`android/app/build.gradle`の先頭にある`applicationId`を編集します。

```diff
defaultConfig {
-       applicationId "com.capacitorjs.app"
+       applicationId "com.mycompany.myapp"
```

## App Name の変更

アプリ名を変更するには、`strings.xml`の`app_name` の値を変更します:

```xml
<string name="app_name">MyApp</string>
```

特にアプリが単一のアクティビティを持っている場合は、アクティビティ名を一致させるために変更することは意味があるかもしれません:

```xml
<string name="title_activity_main">MyApp</string>
```

## ディープリンク（別名：Android アプリリンク）

> Deep Links の詳しいガイドは [こちら](/main/guides/deep-links.md) をご覧ください。

Android App Links で Deeplinks を有効にするには、公式 Android ガイドの [Adding Android App Links](https://developer.android.com/studio/write/app-link-indexing) を参照してください。Android Studio には、App Links を設定するための便利なウィザードが付属しています。

設定が完了すると、[App API の getLaunchUrl](/apis/app.md#getlaunchurl) はアプリが起動された URL を提供し、[appUrlOpen イベント](/apis/app.md#addlistenerpause-) はアプリが新しい App Link ディープリンクを受信すると起動します。

## URL Schemes

アプリは起動時にカスタム URL に応答することができるため、ディープリンクやアプリの操作を処理することができます。

URL を変更するには、`strings.xml`のこの行を検索します。これを bundle/app id に設定することをお勧めします。

```xml
<string name="custom_url_scheme">com.capacitorjs.myapp</string>
```

この例では、`com.cacitorjs.myapp://`というスキームの URL に反応します。

アプリの起動に使用したカスタム URL を取得するには、この上の Deeplinks セクションを参照してください。

## 権限の設定

Androidでは、アプリに必要な権限は`AndroidManifest.xml`の`<manifest>`タグ内で定義されます。通常はファイルの下部にあります。

たとえば、ネットワークのアクセス許可を追加すると次のようになります:

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
package="com.getcapacitor.myapp">
    <activity>
      <!-- other stuff -->
    </activity>

    <!-- More stuff -->

    <!-- Your permissions -->

    <!-- Network API -->
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
</manifest>
```

一般的には、選択したプラグインがパーミッションの設定を求めてきます。このファイルに追加してください。

## ローカルネットワーク上のデバイスへのアクセス

Android 17（API レベル 37）では、実行時権限 `ACCESS_LOCAL_NETWORK` が導入されました。Capacitor 9 以降では、LAN 内のサーバー、プリンター、スマートホーム機器などに接続するためにこの権限が必要です。インターネット接続や Android 16 以前の端末の動作は変わりません。

権限がないと、ローカルネットワークのアドレスへの接続は明確なエラーを示さずに失敗します。HTTP リクエスト（`CapacitorHttp`、`fetch`、`XMLHttpRequest` を含む）、WebSocket、TCP 接続はタイムアウトし、UDP ソケットは `EPERM` で失敗します。

ローカルネットワーク上のデバイスにアクセスする手順は次のとおりです。

1. `AndroidManifest.xml` の `<manifest>` タグ内で権限を宣言します。

   ```xml
   <uses-permission android:name="android.permission.ACCESS_LOCAL_NETWORK" />
   ```

   古いバージョンの Android はこの宣言を無視します。

2. ローカルアドレスに最初のリクエストを送る前に、実行時に権限を要求します。Capacitor に専用プラグインは同梱されていません。対応するコミュニティプラグインを使うか、[独自のプラグイン](/main/android/custom-code.md)で権限を宣言し、[権限リクエストの手順](/plugins/creating-plugins/android-guide.md#permissions)を実装してください。Android の標準ダイアログでは「付近のデバイス」へのアクセスとして表示され、ローカルネットワークへの言及はありません。

権限を付与すると、Web View とネイティブコードの両方を含むアプリ全体に適用されます。ユーザーが2回拒否するとダイアログが表示されなくなるため、**設定** > **アプリ** > 対象アプリ > **権限** > **付近のデバイス** で許可する必要があります。メニュー名は端末によって異なる場合があります。

:::note
ローカルアドレスへの平文 HTTP リクエストには、アプリで平文通信を有効にする設定も必要です。[Android の平文通信の設定](https://developer.android.com/privacy-and-security/security-config#CleartextTrafficOptIn)を参照してください。
:::

:::note
[Live Reload](/main/guides/live-reload.md)やローカルアドレスの `server.url` を使い、Web View が LAN 上からアプリを読み込む場合にも権限が必要です。この場合、ページ自体を読み込めず、アプリから権限を要求できません。回避方法は [Android 17 の Live Reload](/main/guides/live-reload.md#android-17-の-live-reload)を参照してください。
:::

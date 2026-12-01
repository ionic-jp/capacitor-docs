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

## Accessing Devices on the Local Network

Android 17 (API level 37) introduces the `ACCESS_LOCAL_NETWORK` runtime permission. From Capacitor 9 onwards, apps need this permission to connect to devices on the local network (LAN), such as a local server, a printer, or a smart-home device. Connections to the internet are not affected, and nothing changes on devices running Android 16 or lower.

Without the permission, connections to local network addresses fail without a clear error. HTTP requests (including `CapacitorHttp`, `fetch` and `XMLHttpRequest`), WebSocket connections and TCP connections time out, and UDP sockets fail with `EPERM`.

To access local network devices:

1. Declare the permission in `AndroidManifest.xml`, inside the `<manifest>` tag:

   ```xml
   <uses-permission android:name="android.permission.ACCESS_LOCAL_NETWORK" />
   ```

   Older Android versions ignore this entry.

2. Request the permission at runtime, before your app's first request to a local network address. Capacitor doesn't include a plugin for this. You can use a community plugin that requests it, or [write your own Capacitor plugin](/main/android/custom-code.md) that declares the permission and uses the [permission request flow](/plugins/creating-plugins/android-guide.md#permissions). Android shows the standard permission dialog, which describes the permission as access to "Nearby devices" and doesn't mention the local network.

Once granted, the permission applies to the whole app, including requests made from the Web View and from native code. If the user denies the request twice, Android stops showing the dialog and they have to grant the permission in the system settings instead: **Settings** > **Apps** > your app > **Permissions** > **Nearby devices**. The exact menu names can vary by device.

:::note
Plain HTTP requests to local network addresses also require cleartext traffic to be enabled for your app. See the [Android documentation on opting in to cleartext traffic](https://developer.android.com/privacy-and-security/security-config#CleartextTrafficOptIn).
:::

:::note
The permission is also required when the Web View loads your app from a local network address, for example when using [Live Reload](/main/guides/live-reload.md) or setting `server.url` to a local address. In that case the page can't load at all, so your app can't request the permission itself. See [Live Reload on Android 17](/main/guides/live-reload.md#live-reload-on-android-17) for how to work around this.
:::

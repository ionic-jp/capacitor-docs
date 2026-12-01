---
title: Live Reload
description: Live Reloadを使用すると、デバイスやシミュレータ上でアプリのウェブとネイティブの部分を簡単にデバッグできます。
contributors:
  - dotNetkow
slug: /guides/live-reload
---

# Live Reload

Live Reload は、アプリのウェブ部分とデバイスハードウェアやシミュレータの Native 機能の両方をデバッグするのに便利です。コードを変更するたびに新しい Native バイナリをデプロイするのではなく、アプリの変更が検出されるとブラウザ(または Web ビュー)を自動的にリロードします。

> デバイス上で実行している場合は、そのデバイスがコンピュータと同じ Wi-Fi ネットワーク上にあることを確認します。

## Ionic CLI を利用する

Ionic CLI には完全なLive Reload 機能が含まれており、以下で手動で説明するすべての手順が自動化されています。 `native-run` (デバイスやシミュレータ/エミュレータ上で Native バイナリを実行するためのクロスプラットフォームコマンドラインユーティリティ)と一緒にインストールします:

```bash
npm install -g @ionic/cli native-run
```

次に `ionic cap run` コマンドを使って Live Reload を開始します:

```bash
ionic cap run android -l --external
ionic cap run ios -l --external
```

これによって `ionic build` を行い、Web アセットを Native プラットフォームにコピーします。そして Native プロジェクトの IDE を開きます(Xcode for iOS, Android Studio for Android)。

`capacitor.config.json` の設定を読み込んで `server` が自動的に起動しますが、コマンドを終了すると自動的に削除されます。 `ionic cap run` コマンドの詳しくは、 [こちらをご覧ください](https://ionicframework.com/docs/cli/commands/capacitor-run)。

## Framework CLI を使う

Capacitor は Live Reload 機能を備えた CLI に対応しています。

まず、LAN 上のコンピュータの IP アドレスを確認します。

- macOS の場合、 `ifconfig` を実行します。 IP アドレスは、 `inet` の後の `en0` エントリの下に表示されます。または、システム環境設定->ネットワーク->(アクティブなネットワークを選択)を開き、ステータスに表示されている IP を探します。
- Windows の場合、`ipconfig` を実行して `IPv4` address をご確認ください。

次に、ローカル Web サーバーを起動します。LAN からアクセスできるようにするには、サーバーを `0.0.0.0` にバインドする必要があります。実行するコマンドはさまざまですが、通常は次のようになります:

```bash
npm run start
```

> react-scripts では `HOST=0.0.0.0 npm run start` を使ってください。

`capacitor.config.json` の中で、 `server` キーをつくって、 `url` フィールドにローカル Web サーバーの IP アドレスとポートを設定します:

```json
"server": {
  "url": "http://192.168.1.68:8100",
  "cleartext": true
},
```

次に `npx cap copy` を実行して、Capacitor の設定と Web アセットを Native プロジェクトにコピーします。

NativeIDE を開いていない場合は開いてください:

```bash
npx cap open ios
npx cap open android
```

最後に、Run ボタンをクリックしてアプリを起動し、Live Reload を使い始めます。

> サーバー構成をコミットしないように注意してください。

Alternatively to setting `url` in `capacitor.config.json`, you can set the live reload url directly from the CLI when running the app from the command line:

```bash
npx cap run --url http://192.168.1.68:8100
```

## Android 17 の Live Reload

Android 17（API レベル 37）では、API 37 を対象とするアプリが LAN 上のデバイスに接続するには `ACCESS_LOCAL_NETWORK` 権限が必要です。Live Reload で開発用コンピューターの LAN アドレスからアプリを読み込む場合も対象です。`capacitor.config.json` の `server.url` と `npx cap run --url` の両方に適用され、CLI が作成する `server` 設定も含まれます。

権限がないと、Web View はページを読み込めず `net::ERR_LOCAL_NETWORK_PERMISSION_MISSING` を表示します。権限要求を行うページ自体が開かないため、Android の権限ダイアログも表示されません。キャッシュしたページは開けることがあるため、権限が有効かを確かめるにはアプリのデータを消去してください。

Android 17 以降で `npx cap run android --url` を使うと、CLI が設定を行います。権限はビルド中だけ宣言され、プロジェクトの `AndroidManifest.xml` は元のままです。インストール後、CLI は `adb` で権限を付与し、アプリを再起動してページを読み込みます。Live Reload 以外で LAN に接続する場合は、アプリ自身で権限を宣言・要求する必要があります。

`capacitor.config.json` で `server.url` を指定し、Android Studio から実行する場合など、`--url` を使わない場合は次のどちらかを行います。

- **`adb` で権限を付与する。** あらかじめ `AndroidManifest.xml` に権限を宣言してください。インストール後、`com.example.app` をアプリのパッケージ ID に置き換えて次を実行します。

  ```bash
  adb shell pm grant com.example.app android.permission.ACCESS_LOCAL_NETWORK
  ```

  アプリのデータを消去したりアンインストールしたりすると権限が取り消されるため、その後はコマンドを再実行してください。

- **端末の設定で権限を付与する。** **設定** > **アプリ** > 対象アプリ > **権限** > **付近のデバイス** を開き、**許可**を選択します。`AndroidManifest.xml` に宣言していれば、実行時にまだ要求していなくても設定に表示されます。メニュー名は端末によって異なる場合があります。

本番環境で `server.url` にローカルアドレスを指定してコンテンツを読み込むアプリにも同じ制限があり、ユーザーが端末の設定で権限を付与する必要があります。詳しくは[ローカルネットワーク上のデバイスへのアクセス](/main/android/configuration.md#ローカルネットワーク上のデバイスへのアクセス)を参照してください。

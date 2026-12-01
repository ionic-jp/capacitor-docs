---
title: Live Reload
description: Use Live Reload to easily debug the web and native portions of an app on a device or simulator.
contributors:
  - dotNetkow
slug: /guides/live-reload
---

# Live Reload

Live Reload is useful for debugging both the web portion of an app as well as native functionality on device hardware or simulators. Rather than deploy a new native binary every time you make a code change, it reloads the browser (or Web View) when changes in the app are detected.

> If running on a device, make sure it is on the same Wi-Fi network as your computer.

## Using with Ionic CLI

The Ionic CLI includes a complete Live Reload experience, automating all of the steps that are detailed manually below. Install it along with `native-run` (a cross-platform command-line utility for running native binaries on devices and simulators/emulators):

```bash
npm install -g @ionic/cli native-run
```

Next, use the `ionic cap run` command to start the Live Reload process:

```bash
ionic cap run android -l --external
ionic cap run ios -l --external
```

This performs an `ionic build`, copies web assets into the specified native platform, then opens the IDE for your native project (Xcode for iOS, Android Studio for Android).

The `server` entry automatically created in `capacitor.config.json` is removed after the command terminates. For complete details on the `ionic cap run` command, [see here](https://ionicframework.com/docs/cli/commands/capacitor-run).

## Using with Framework CLIs

Capacitor supports CLIs with live reload capability.

First, determine your computer's IP address on your LAN.

- On macOS, run `ifconfig`. The IP address is listed under `en0` entry, after `inet`. Alternatively, open System Preferences -> Network -> (select active network) then find the IP listed under Status.
- On Windows, run `ipconfig`. Look for the `IPv4` address.

Next, start your local web server. The server must be bound to `0.0.0.0` in order to be accessible from the LAN. The command to run will vary, but is typically:

```bash
npm run start
```

> With react-scripts, use `HOST=0.0.0.0 npm run start`

Within `capacitor.config.json`, create a `server` entry then configure the `url` field using the local web server's IP address and port:

```json
"server": {
  "url": "http://192.168.1.68:8100",
  "cleartext": true
},
```

Next, run `npx cap copy` to copy the updated Capacitor config into all native projects.

Open the native IDE if it's not already open:

```bash
npx cap open ios
npx cap open android
```

Finally, click the Run button to launch the app and start using Live Reload.

> Be careful not to commit the server config to source control.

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

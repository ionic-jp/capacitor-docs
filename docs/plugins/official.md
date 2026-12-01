---
title: Capacitorプラグイン
description: Capacitorプラグイン
sidebar_label: Officialプラグイン
contributors:
  - mlynch
  - jcesarmobile
  - ehorodyski-ionic
slug: /apis
---

# 公式プラグイン

公式プラグインは Capacitor チームがメンテナンスしており、よく使われるネイティブ API を Capacitor アプリから利用できます。

各プラグインの API ドキュメントは、以下の一覧から参照できます。

## バージョン管理

### npm タグ（`latest` と `latest-X`）

Capacitor では、互換性のあるバージョンのプラグインをインストールしやすいように、専用の npm タグを用意しています。

- `latest` タグは、そのプラグインの最新版をインストールします。
- Capacitor X に対応する公式プラグインの最新版をインストールするには、`latest-X`（例: `latest-7`）を使います。
- タグの数字は対応する Capacitor のバージョンを示します。たとえば `latest-7` でインストールされるプラグイン自体のバージョンは v2 や v3 のこともあります。
- `npm install` でこれらのタグを指定すると、対応するバージョン範囲が `package.json` に記録されます。
- このタグの付け方は公式プラグインのものです。コミュニティプラグインでも同じタグを使えるとは限りません。

**Example:**
```bash
npm install @capacitor/camera@latest
# example: v8.0.1
npm install @capacitor/device@latest-7
# example: v7.0.2
```

## 公式プラグイン一覧

- [Action Sheet](/apis/action-sheet.md)
- [App Launcher](/apis/app-launcher.md)
- [App](/apis/app.md)
- [Background Runner](/apis/background-runner.md)
- [Barcode Scanner](/apis/barcode-scanner.md)
- [Browser](/apis/browser.md)
- [Calendar](/apis/calendar.md)
- [Camera](/apis/camera.md)
- [Clipboard](/apis/clipboard.md)
- [Contacts](/apis/contacts.md)
- [Cookies](/apis/cookies.md)
- [Device](/apis/device.md)
- [Dialog](/apis/dialog.md)
- [Filesystem](/apis/filesystem.md)
- [File Transfer](/apis/file-transfer.md)
- [File Viewer](/apis/file-viewer.md)
- [Geolocation](/apis/geolocation.md)
- [Google Maps](/apis/google-maps.md)
- [Haptics](/apis/haptics.md)
- [Health Fitness](/apis/health-fitness.md)
- [Http](/apis/http.md)
- [InAppBrowser](/apis/inappbrowser.md)
- [Keyboard](/apis/keyboard.md)
- [Local LLM 🧪](/apis/local-llm.md)
- [Local Notifications](/apis/local-notifications.md)
- [Motion](/apis/motion.md)
- [Network](/apis/network.md)
- [Preferences](/apis/preferences.md)
- [Privacy Screen](/apis/privacy-screen.md)
- [Push Notifications](/apis/push-notifications.md)
- [Screen Orientation](/apis/screen-orientation.md)
- [Screen Reader](/apis/screen-reader.md)
- [Share](/apis/share.md)
- [Splash Screen](/apis/splash-screen.md)
- [Status Bar](/apis/status-bar.md)
- [System Bars](/apis/system-bars.md)
- [Text Zoom](/apis/text-zoom.md)
- [Toast](/apis/toast.md)

## GitHub

プラグインのソースコードは [GitHub](https://github.com/ionic-team/capacitor-plugins) で公開しています。

---
title: はじめ方
description: JavaScriptとSwiftまたはObjective-Cのネイティブコード間のコミュニケーション
slug: /ios
contributors:
  - dotNetkow
  - mlynch
---

# Capacitor iOS ドキュメンテーション

Capacitor は Native の iOS ブリッジを特徴としており、開発者は JavaScript と Native Swift または Objective-C コードとの間で通信できます。

Capacitor の iOS アプリは、Xcode と　[CocoaPods](https://cocoapods.org/)　で設定・管理されています。

## iOS サポート

iOS 16 以降に対応し、Xcode 27.0 以降が必要です（[環境構築](/main/getting-started/environment-setup.md#iosの要件)を参照）。Capacitor は、非推奨の [UIWebView](https://developer.apple.com/documentation/uikit/uiwebview) に代わり [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview) を使用します。

## iOS プラットフォームの追加

まず、 `@capacitor/ios` パッケージをインストールします。

```bash
npm install @capacitor/ios
```

そして iOS プラットフォームを追加します。

```bash
npx cap add ios
```

## iOS プロジェクトを開く

Xcode でプロジェクトを開くには、次のように実行します:

```bash
npx cap open ios
```

または、Xcode を手動で起動することもできます:

```bash
open ios/App/App.xcworkspace
```

## アプリの実行

アプリを実行するには、コマンドラインで実行する方法と、Xcode で実行する方法があります。

### コマンドラインでの実行

デバイスやシミュレータでプロジェクトを実行するには、次のように実行します:

```bash
npx cap run ios
```

コマンドを実行すると、ターゲットを選択するように促されます。詳しくは [ `run` をご覧ください](/cli/commands/run.md).

### Wireless iOS Devices

To enable running on wireless iOS devices, make sure your device is paired with Finder and select the "Show this iPhone when on Wi-Fi" option:

![Enabling wireless iPhone debugging](../../../static/img/wireless-iphone.png)

Your device should now show up in the list of available devices provided by `npx cap run ios --list`.

### Xcode での実行

Xcode では、まずデバイスやシミュレータを選択し、再生ボタンをクリックしてアプリを実行します。

![Running your app](../../../static/img/v6/docs/ios/running.png)

## トラブルシューティング

使い始めてから何か問題が発生した場合は、 [iOS トラブルシューティングガイド](/main/ios/troubleshooting.md)  を参考にしてください。ヘルプが必要な場合は、お気軽に [ディスカッションを開いてください](https://github.com/ionic-team/capacitor/discussions/) をご利用ください。

## 次のステップ

これで、アプリの開発と構築を続ける準備が整いました。利用可能な様々な API、Capacitor や Cordova のプラグイン、またはカスタムネイティブコードを使用して、アプリの残りの部分を構築してください。

## Further Reading

各トピックの詳細については、以下のガイドを参照してください。

[iOS の設定とパーミッションの設定 &#8250;](/main/ios/configuration.md)

[iOS 用のネイティブプラグインの構築 &#8250;](/plugins/creating-plugins/ios-guide.md)

---
title: Environment Setup
description: Setting up a development environment for Capacitor
slug: /getting-started/environment-setup
---

# Environment Setup

Capacitor has three officially supported application targets: Android, iOS, and Web. In order to create applications for all three platforms, you'll need to install all of the following dependencies. If you are not targeting one of the native mobile targets, you can skip the associated section.

## Core Requirements

Capacitor アプリの開発には Node.js 24 以降が必要です。[Node.js 公式サイト](https://nodejs.org)のインストーラー、JavaScript ツールマネージャーの [Volta](https://volta.sh/)、または [Homebrew](https://brew.sh/) や [Chocolatey](https://chocolatey.org/) などのパッケージマネージャーでインストールできます。

Once you have installed Node, open your terminal of choice and type in the following command to make sure node is properly installed

```bash
node --version
# v24.19.0
```

With Node installed, you can get started with creating Progressive Web Applications (PWA) with Capacitor.

### npm 12

npm 12 では、Capacitor プロジェクトに影響するデフォルトの動作が2つ変わりました。yarn または pnpm を使う場合、この節の手順は不要です。

#### インストールスクリプトのブロック

npm 12 では、承認するまで依存パッケージのインストールスクリプトが実行されません。`npm install` 自体は成功するため、ビルドの失敗や実行時に一部機能が動作しないことで初めて気付く場合があります。

`npx cap doctor` を実行すると、スクリプトがブロックされたパッケージの一覧を確認できます。`npx cap migrate` でも報告されます。実行を許可するには各パッケージを承認し、再ビルドします。

```bash
npm install-scripts approve <package>
npm rebuild
```

承認だけではスクリプトは実行されないので、`npm rebuild` を実行してください。承認はバージョン単位のため、パッケージの更新後は同じ手順を繰り返します。

#### Git の依存関係

npm 12 は Git リポジトリからのインストールを拒否し、`EALLOWGIT` エラーを返します。リリース前の Capacitor の修正を試すには、GitHub の代わりに npm の `nightly` 版または `dev` 版をインストールします。

```bash
npm install @capacitor/core@nightly
```

Git の依存関係が必要な場合は、`--allow-git=root` を渡し、プロジェクトの `package.json` に記載した Git 依存関係を許可します。

## iOS Requirements

To build iOS apps, you will need **macOS**. While there are solutions like [Ionic Appflow](http://ionicframework.com/appflow) that can be used to perform iOS cloud builds if you don't have a Mac, it is highly recommended to have the tools available to you locally in order to properly test your Capacitor application.

In order to develop iOS applications using Capacitor, you will need two additional dependencies:

- Xcode
- Xcode Command Line Tools

Once you've installed the core requirements, as well as Xcode, Xcode Command Line Tools, you'll be able to create both iOS applications and PWAs.

### Xcode

Xcode は、macOS、iOS、iPadOS のネイティブアプリを開発するための Apple の IDE です。Mac の [App Store](https://apps.apple.com/us/app/xcode/id497799835?mt=12) からインストールできます。Capacitor 9 には Xcode 27.0 以降が必要です。

### Xcode Command Line Tools

The Xcode command line tools are additional tools not included with the core of Xcode that are required for building and testing your application. Once Xcode has been installed, you can install the Xcode Command Line Tools by running the following command in your terminal:

```bash
xcode-select --install
```

After inputting your password and waiting for a few minutes for the packages to install, you can verify that the tools are installed by running the following command:

```bash
xcode-select -p
# /Applications/Xcode.app/Contents/Developer
```

### Optional dependencies

The following dependencies are optional for using Capacitor on iOS.

If you need to use CocoaPods as a dependency manager for native iOS packages, then you should install these two package managers:

- Homebrew
- CocoaPods

We recommend using [Swift Package Manager](https://docs.swift.org/swiftpm/documentation/packagemanagerdocs) (SPM) as the dependency manager for iOS. If you don't need CocoaPods, then you can use SPM and skip the install of those two dependencies.

#### Homebrew

Homebrew is a package manager for macOS packages. You need to install it in order to install CocoaPods for both Intel and Apple Silicon Macs.

To install Homebrew, run the following bash command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

:::info
Don't just trust us! This is how [brew.sh](https://brew.sh) recommends installing Homebrew.
:::

If you do not want to install Homebrew, alternative, but not recommended, instructions can be found below.

#### CocoaPods

CocoaPods was the default iOS dependency manager in Capacitor 7 and earlier. Since Capacitor 8, the default has been replaced with SPM, but you can still use CocoaPods as an alternative if your project needs it, by passing `--packagemanager CocoaPods` to `npx cap add ios` command.

You can install [CocoaPods](https://cocoapods.org/) by running the following command in your terminal

```bash
brew install cocoapods
```

You can verify that CocoaPods has installed correctly by running the following command.

```bash
pod --version
# 1.12.1
```

##### Installing CocoaPods without Homebrew

You can install CocoaPods directly with Ruby Gem. To install it, you can run the following command.
```
sudo gem install cocoapods
```

For running without sudo see [CocoaPods sudo-less installation docs](https://guides.cocoapods.org/using/getting-started.html#sudo-less-installation)

## Android Requirements

In order to develop Android applications using Capacitor, you will need two additional dependencies:

- Android Studio
- An Android SDK installation

:::note
You do not need to separately install the Java Development Kit (JDK). Android Studio
will automatically install the proper JDK for you.
:::

Once you've installed the core requirements, as well as an Android SDK with Android Studio, you'll be able to create both Android applications and PWAs.

### Android Studio

Android Studio は、Android ネイティブアプリを開発するための Google の IDE です。[Android Studio のダウンロードページ](https://developer.android.com/studio)からインストールできます。Capacitor 9 には Android Studio 2026.1.4 以降が必要です。

### Android SDK

Once Android Studio has been installed, you need to install an Android SDK package.

Android アプリの開発には Android SDK のパッケージが必要です。Android SDK Tools と、API 26 以降の Android SDK Platforms をインストールしてください。

In Android Studio, open **Tools -> SDK Manager** from the menu and install the platform versions you'd like to test with in the **SDK Platforms** tab:

![SDK Platforms](/img/v6/docs/android/sdk-platforms.png)

開発を始めるには、API を1バージョンだけインストールすれば十分です。上の画像では Android 9（API 28）と Android 10（API 29）の SDK が選択されています。最新の安定版は Android 17（API 37）です。
---
title: 環境のセットアップ
description: Capacitorの開発環境のセットアップ
slug: /getting-started/environment-setup
---

# 環境のセットアップ

Capacitorには、公式にサポートされている3つのアプリケーションターゲットがあります：Android、iOS、およびWeb。3つのプラットフォームすべてのアプリケーションを作成するには、以下のすべての依存関係をインストールする必要があります。ネイティブモバイルターゲットのいずれかをターゲットにしない場合は、関連するセクションをスキップできます。

## コア要件

Capacitor アプリの開発には Node.js 24 以降が必要です。[Node.js 公式サイト](https://nodejs.org)のインストーラー、JavaScript ツールマネージャーの [Volta](https://volta.sh/)、または [Homebrew](https://brew.sh/) や [Chocolatey](https://chocolatey.org/) などのパッケージマネージャーでインストールできます。

Nodeをインストールしたら、お好みのターミナルを開き、以下のコマンドを入力してnodeが正しくインストールされていることを確認してください

```bash
node --version
# v24.19.0
```

Nodeがインストールされたら、CapacitorでProgressive Web Application（PWA）の作成を開始できます。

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

## iOSの要件

iOSアプリをビルドするには、**macOS**が必要です。Macを持っていない場合にiOSクラウドビルドを実行するために使用できる[Ionic Appflow](http://ionicframework.com/appflow)などのソリューションがありますが、Capacitorアプリケーションを適切にテストするために、ローカルでツールを利用できるようにしておくことを強くお勧めします。

Capacitorを使用してiOSアプリケーションを開発するには、2つの追加の依存関係が必要です：

- Xcode
- Xcode Command Line Tools

コア要件に加えてXcodeとXcode Command Line Toolsをインストールすると、iOSアプリケーションとPWAの両方を作成できるようになります。

### Xcode

Xcode は、macOS、iOS、iPadOS のネイティブアプリを開発するための Apple の IDE です。Mac の [App Store](https://apps.apple.com/us/app/xcode/id497799835?mt=12) からインストールできます。Capacitor 9 には Xcode 27.0 以降が必要です。

### Xcode Command Line Tools

Xcode Command Line Toolsは、Xcodeのコアには含まれていない追加のツールで、アプリケーションのビルドとテストに必要です。Xcodeがインストールされたら、ターミナルで以下のコマンドを実行してXcode Command Line Toolsをインストールできます：

```bash
xcode-select --install
```

パスワードを入力し、パッケージのインストールを数分待った後、以下のコマンドを実行してツールがインストールされていることを確認できます：

```bash
xcode-select -p
# /Applications/Xcode.app/Contents/Developer
```

### オプションの依存関係

以下の依存関係は、iOSでCapacitorを使用する際のオプションです。

ネイティブiOSパッケージの依存関係マネージャーとしてCocoaPodsを使用する必要がある場合は、以下の2つのパッケージマネージャーをインストールする必要があります：

- Homebrew
- CocoaPods

iOSの依存関係マネージャーとして[Swift Package Manager](https://docs.swift.org/swiftpm/documentation/packagemanagerdocs)（SPM）を使用することをお勧めします。CocoaPodsが必要ない場合は、SPMを使用してこれらの2つの依存関係のインストールをスキップできます。

#### Homebrew

HomebrewはmacOSパッケージ用のパッケージマネージャーです。Intel MacとApple Silicon Macの両方でCocoaPodsをインストールするためにインストールする必要があります。

Homebrewをインストールするには、以下のbashコマンドを実行します：

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

:::info
私たちを信じるだけでなく、これは[brew.sh](https://brew.sh)がHomebrewのインストールを推奨している方法です。
:::

Homebrewをインストールしたくない場合は、以下に代替の（推奨されない）手順があります。

#### CocoaPods

CocoaPodsはCapacitor 7以前のデフォルトのiOS依存関係マネージャーでした。Capacitor 8以降、デフォルトはSPMに置き換えられましたが、プロジェクトで必要な場合は、`npx cap add ios`コマンドに`--packagemanager CocoaPods`を渡すことで、代わりにCocoaPodsを使用できます。

ターミナルで以下のコマンドを実行して[CocoaPods](https://cocoapods.org/)をインストールできます

```bash
brew install cocoapods
```

以下のコマンドを実行して、CocoaPodsが正しくインストールされていることを確認できます。

```bash
pod --version
# 1.12.1
```

##### Homebrew を使わずに CocoaPods をインストールする

Ruby Gemで直接CocoaPodsをインストールできます。インストールするには、以下のコマンドを実行します。
```
sudo gem install cocoapods
```

sudoなしで実行する方法については、[CocoaPodsのsudoなしインストールドキュメント](https://guides.cocoapods.org/using/getting-started.html#sudo-less-installation)を参照してください

## Androidの要件

Capacitorを使用してAndroidアプリケーションを開発するには、2つの追加の依存関係が必要です：

- Android Studio
- Android SDKのインストール

:::note
Java Development Kit（JDK）を別途インストールする必要はありません。Android Studio
が適切なJDKを自動的にインストールします。
:::

コア要件に加えてAndroid StudioでAndroid SDKをインストールすると、AndroidアプリケーションとPWAの両方を作成できるようになります。

### Android Studio

Android Studio は、Android ネイティブアプリを開発するための Google の IDE です。[Android Studio のダウンロードページ](https://developer.android.com/studio)からインストールできます。Capacitor 9 には Android Studio 2026.1.4 以降が必要です。

### Android SDK

Android Studioがインストールされたら、Android SDKパッケージをインストールする必要があります。

Android アプリの開発には Android SDK のパッケージが必要です。Android SDK Tools と、API 26 以降の Android SDK Platforms をインストールしてください。

Android Studioで、メニューから**Tools -> SDK Manager**を開き、**SDK Platforms**タブでテストしたいプラットフォームバージョンをインストールします：

![SDK Platforms](/img/v6/docs/android/sdk-platforms.png)

開発を始めるには、API を1バージョンだけインストールすれば十分です。上の画像では Android 9（API 28）と Android 10（API 29）の SDK が選択されています。最新の安定版は Android 17（API 37）です。
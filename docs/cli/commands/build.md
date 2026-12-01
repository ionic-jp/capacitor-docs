---
title: CLI Command - cap build
description: Capacitor CLI - cap build
sidebar_label: build
---

# Capacitor CLI - cap build

ネイティブプロジェクトをビルドし、署名済みの AAB、APK、または IPA ファイルを作成します。ビルドオプションはコマンドラインまたは Capacitor の設定ファイルで指定できます。

```bash
npx cap build [options] <platform>
```

<strong>Inputs:</strong>

- `platform`（必須）: `android` または `ios`

<strong>Options:</strong>

- `--scheme <scheme-to-build>`: ビルドする iOS Scheme（デフォルトは `App`）
- `--flavor <flavor-to-build>`: ビルドする Android Flavor
- `--keystorepath <path>`: キーストアファイルのパス
- `--keystorepass <keystore-password>`: キーストアのパスワード
- `--keystorealias <alias>`: キーストア内の鍵のエイリアス
- `--configuration <name>`: iOS Scheme の構成名
- `--keystorealiaspass <alias-password>`: 鍵のエイリアスに対応するパスワード
- `--androidreleasetype <release-type>`: `AAB` または `APK`
- `--signing-type <signingtype>`: Android アプリの署名に使うプログラム。`apksigner` または `jarsigner` を指定できます（デフォルトは `jarsigner`）。
- `--xcode-team-id <xcodeTeamID>`: アーカイブのビルドとエクスポートに使用する開発チーム
- `--xcode-export-method <xcodeExportMethod>`: xcodebuild がアーカイブをエクスポートする方法。`app-store-connect`（デフォルト）、`release-testing`、`enterprise`、`debugging`、`developer-id`、`mac-application`、`validation` から選べます。
- `--xcode-signing-style <xcodeSigningStyle>`: 配布用 iOS アプリのビルド時に使用する署名方式。`automatic`（デフォルト）または `manual` を指定します。
- `--xcode-signing-certificate <xcodeSigningCertificate>`: iOS ビルドの署名に使用する証明書の名前、SHA-1 ハッシュ、または自動選択用の値
- `--xcode-provisioning-profile <xcodeProvisioningProfile>`: iOS ビルドに使用するプロビジョニングプロファイルの名前または UUID

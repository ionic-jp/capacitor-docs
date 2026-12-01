---
title: File Viewer Capacitor Plugin API
description: FileViewer API を使うと、ファイルを開いたり、メディアをプレビューしたりできます。Web では利用できません。
custom_edit_url: https://github.com/ionic-team/capacitor-file-viewer/blob/next/packages/capacitor-plugin/README.md
editApiUrl: https://github.com/ionic-team/capacitor-file-viewer/blob/next/packages/capacitor-plugin/src/definitions.ts
sidebar_label: File Viewer
---

# @capacitor/file-viewer

FileViewer API を使うと、ファイルを開いたり、メディアをプレビューしたりできます。Web では利用できません。

メディアのプレビューは現在 iOS のみ対応しており、内蔵プレーヤーを使用します。

## Install

```bash
npm install @capacitor/file-viewer
npx cap sync
```

## Example

```typescript
import { FileViewer } from "@capacitor/file-viewer";

// can use a plugin like @capacitor/filesystem to get the full path to the file
const openDocument = async () => {
  await FileViewer.openDocumentFromLocalPath({
    path: "path/to/file.pdf"
  });
};

// ios-specific
const previewMedia = async () => {
  await FileViewer.previewMediaContentFromUrl({
    path: "https://url_hosting_media/file.mp4"
  });
}
```

## API

<docgen-index>

* [`openDocumentFromLocalPath(...)`](#opendocumentfromlocalpath)
* [`openDocumentFromResources(...)`](#opendocumentfromresources)
* [`openDocumentFromUrl(...)`](#opendocumentfromurl)
* [`previewMediaContentFromLocalPath(...)`](#previewmediacontentfromlocalpath)
* [`previewMediaContentFromResources(...)`](#previewmediacontentfromresources)
* [`previewMediaContentFromUrl(...)`](#previewmediacontentfromurl)
* [Interfaces](#interfaces)
* [Type Aliases](#type-aliases)

</docgen-index>

エラーコードの一覧は [Errors](#errors) を参照してください。

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

File Viewer API

Android と iOS のネイティブアプリでのみ利用できます。Web や PWA では利用できません。

### openDocumentFromLocalPath(...)

```typescript
openDocumentFromLocalPath(options: OpenFromLocalPathOptions) => Promise<void>
```

ローカルファイルシステムに保存されたファイルを開きます。

| Param         | Type                                                                          |
| ------------- | ----------------------------------------------------------------------------- |
| **`options`** | <code><a href="#openfromlocalpathoptions">OpenFromLocalPathOptions</a></code> |

**Since:** 1.0.0

--------------------


### openDocumentFromResources(...)

```typescript
openDocumentFromResources(options: OpenFromResourcesOptions) => Promise<void>
```

アプリのリソースに含まれるファイルを開きます。

| Param         | Type                                                                          |
| ------------- | ----------------------------------------------------------------------------- |
| **`options`** | <code><a href="#openfromresourcesoptions">OpenFromResourcesOptions</a></code> |

**Since:** 1.0.0

--------------------


### openDocumentFromUrl(...)

```typescript
openDocumentFromUrl(options: OpenFromUrlOptions) => Promise<void>
```

指定した URL のファイルを開きます。

| Param         | Type                                                              |
| ------------- | ----------------------------------------------------------------- |
| **`options`** | <code><a href="#openfromurloptions">OpenFromUrlOptions</a></code> |

**Since:** 1.0.0

--------------------


### previewMediaContentFromLocalPath(...)

```typescript
previewMediaContentFromLocalPath(options: PreviewMediaFromLocalPathOptions) => Promise<void>
```

ローカルファイルシステムに保存されたメディアファイル（動画）をプレビューします。
プレビューは iOS でのみ利用できます。Android では `openDocumentFromLocalPath` と同じ動作になります。

| Param         | Type                                                                          |
| ------------- | ----------------------------------------------------------------------------- |
| **`options`** | <code><a href="#openfromlocalpathoptions">OpenFromLocalPathOptions</a></code> |

**Since:** 1.0.0

--------------------


### previewMediaContentFromResources(...)

```typescript
previewMediaContentFromResources(options: PreviewMediaFromResourcesOptions) => Promise<void>
```

アプリのリソースに含まれるメディアファイル（動画）をプレビューします。
プレビューは iOS でのみ利用できます。Android では `openDocumentFromResources` と同じ動作になります。

| Param         | Type                                                                          |
| ------------- | ----------------------------------------------------------------------------- |
| **`options`** | <code><a href="#openfromresourcesoptions">OpenFromResourcesOptions</a></code> |

**Since:** 1.0.0

--------------------


### previewMediaContentFromUrl(...)

```typescript
previewMediaContentFromUrl(options: PreviewMediaFromUrlOptions) => Promise<void>
```

指定した URL のメディアファイル（動画）をプレビューします。
プレビューは iOS でのみ利用できます。Android では `openDocumentFromUrl` と同じ動作になります。

| Param         | Type                                                              |
| ------------- | ----------------------------------------------------------------- |
| **`options`** | <code><a href="#openfromurloptions">OpenFromUrlOptions</a></code> |

**Since:** 1.0.0

--------------------


### Interfaces


#### OpenFromLocalPathOptions

| Prop       | Type                | Description                                | Since |
| ---------- | ------------------- | ------------------------------------------ | ----- |
| **`path`** | <code>string</code> | 開くファイルの絶対パス。 | 1.0.0 |


#### OpenFromResourcesOptions

| Prop       | Type                | Description                                    | Since |
| ---------- | ------------------- | ---------------------------------------------- | ----- |
| **`path`** | <code>string</code> | 開くリソースファイルの相対パス。 | 1.0.0 |


#### OpenFromUrlOptions

| Prop      | Type                | Description                                 | Since |
| --------- | ------------------- | ------------------------------------------- | ----- |
| **`url`** | <code>string</code> | 開くファイルの URL。 | 1.0.0 |


### Type Aliases


#### PreviewMediaFromLocalPathOptions

<code><a href="#openfromlocalpathoptions">OpenFromLocalPathOptions</a></code>


#### PreviewMediaFromResourcesOptions

<code><a href="#openfromresourcesoptions">OpenFromResourcesOptions</a></code>


#### PreviewMediaFromUrlOptions

<code><a href="#openfromurloptions">OpenFromUrlOptions</a></code>

</docgen-api>

### Errors

Android と iOS のネイティブアプリでは、エラーの内容に応じて次のコードが返されます。

| Error code        | Platform(s)      | Message                      |
|-------------------|------------------|------------------------------|
| OS-PLUG-FLVW-0004 | Android, iOS     | The file you are trying to open does not exist. |
| OS-PLUG-FLVW-0005 | Android, iOS     | The URL you are trying to open is malformed. |
| OS-PLUG-FLVW-0006 | Android, iOS     | Path of the file to open is either null or empty. |
| OS-PLUG-FLVW-0007 | Android, iOS     | URL to open is either null or empty. |
| OS-PLUG-FLVW-0008 | Android, iOS     | Could not open the file. |
| OS-PLUG-FLVW-0009 | Android, iOS     | Invalid parameters. |
| OS-PLUG-FLVW-0010 | Android          | There is no app to open this file. |
| OS-PLUG-FLVW-0011 | iOS              | Capacitor bridge isn’t initialized. |
| OS-PLUG-FLVW-0012 | iOS              | The download failed. |
| OS-PLUG-FLVW-0013 | iOS              | The file has no extension. |
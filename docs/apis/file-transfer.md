---
title: File Transfer Capacitor Plugin API
description: FileTransfer API を使うと、ファイルをダウンロードまたはアップロードできます。
custom_edit_url: https://github.com/ionic-team/capacitor-file-transfer/blob/next/packages/capacitor-plugin/README.md
editApiUrl: https://github.com/ionic-team/capacitor-file-transfer/blob/next/packages/capacitor-plugin/src/definitions.ts
sidebar_label: File Transfer
---

# @capacitor/file-transfer

FileTransfer API を使うと、ファイルをダウンロードまたはアップロードできます。

## Install

```bash
npm install @capacitor/file-transfer
npx cap sync
```

## Example

### Download

```typescript
import { FileTransfer } from '@capacitor/file-transfer';
import { Filesystem, Directory } from '@capacitor/filesystem';

// First get the full file path using Filesystem
const fileInfo = await Filesystem.getUri({
  directory: Directory.Data,
  path: 'downloaded-file.pdf'
});

try {
    // Then use the FileTransfer plugin to download
    await FileTransfer.downloadFile({
        url: 'https://example.com/file.pdf',
        path: fileInfo.uri,
        progress: true
    });
} catch(error) {
    if (error.code === 'OS-PLUG-FLTR-0010') {
      // HTTP error - see `FileTransferError` for details on fields available in `errorData`
      let errorData = error.data;
      this.showError('Upload failed: ' + errorData.httpStatus + '; ' + errorData.body);
    } else {
      // other errors - use `error.code` and `error.message` for more information.
      this.showError('Upload failed: ' + error.code + '; ' + error.message);
    }
}

// Progress events
FileTransfer.addListener('progress', (progress) => {
  console.log(`Downloaded ${progress.bytes} of ${progress.contentLength}`);
});
```

### Upload

```typescript
import { FileTransfer } from '@capacitor/file-transfer';
import { Filesystem, Directory } from '@capacitor/filesystem';

// First get the full file path using Filesystem
const fileInfo = await Filesystem.getUri({
  directory: Directory.Cache,
  path: 'image_upload.png'
});

try {
    // Then use the FileTransfer plugin to upload
    const result = await FileTransfer.uploadFile({
        url: 'https://example.com/upload_api',
        path: fileInfo.uri,
        chunkedMode: true,
        headers: {
            // Upload uses `multipart/form-data` by default.
            // If you want to avoid that, you can set the 'Content-Type' header explicitly.
            'Content-Type': 'application/octet-stream',
        },
        progress: false
    });
    // get server response and other info from result - see `UploadFileResult` interface
} catch(error) {
    if (error.code === 'OS-PLUG-FLTR-0010') {
      // HTTP error - see `FileTransferError` for details on fields available in `errorData`
      let errorData = error.data;
      this.showError('Upload failed: ' + errorData.httpStatus + '; ' + errorData.body);
    } else {
      // other errors - use `error.code` and `error.message` for more information.
      this.showError('Upload failed: ' + error.code + '; ' + error.message);
    }
}
```

## API

<docgen-index>

* [`downloadFile(...)`](#downloadfile)
* [`uploadFile(...)`](#uploadfile)
* [`addListener('progress', ...)`](#addlistenerprogress-)
* [`removeAllListeners()`](#removealllisteners)
* [Interfaces](#interfaces)

</docgen-index>

一部のオプションは `@capacitor/core` の `HttpOptions` に由来します。このプラグインが使用するパラメーターは以下のとおりです。

エラーコードの一覧は [Errors](#errors) を参照してください。

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### downloadFile(...)

```typescript
downloadFile(options: DownloadFileOptions) => Promise<DownloadFileResult>
```

サーバーに HTTP リクエストを送り、指定した場所にファイルをダウンロードします。

サーバーが HTTP エラー（404 や 500 など）を返すと、Promise は reject されます。
Android と iOS では、`error.data` の <a href="#filetransfererror">`FileTransferError`</a> インターフェースから HTTP エラーレスポンスの詳細を取得できます。Web では利用できません。

| Param         | Type                                                                |
| ------------- | ------------------------------------------------------------------- |
| **`options`** | <code><a href="#downloadfileoptions">DownloadFileOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#downloadfileresult">DownloadFileResult</a>&gt;</code>

**Since:** 1.0.0

--------------------


### uploadFile(...)

```typescript
uploadFile(options: UploadFileOptions) => Promise<UploadFileResult>
```

HTTP リクエストでファイルをサーバーにアップロードします。

サーバーが HTTP エラー（404 や 500 など）を返すと、Promise は reject されます。
Android と iOS では、`error.data` の <a href="#filetransfererror">`FileTransferError`</a> インターフェースから HTTP エラーレスポンスの詳細を取得できます。Web では利用できません。

| Param         | Type                                                            |
| ------------- | --------------------------------------------------------------- |
| **`options`** | <code><a href="#uploadfileoptions">UploadFileOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#uploadfileresult">UploadFileResult</a>&gt;</code>

**Since:** 1.0.0

--------------------


### addListener('progress', ...)

```typescript
addListener(eventName: "progress", listenerFunc: (progress: ProgressStatus) => void) => Promise<PluginListenerHandle>
```

ファイルのダウンロードまたはアップロードの進捗を受け取るリスナーを登録します。

| Param              | Type                                                                             |
| ------------------ | -------------------------------------------------------------------------------- |
| **`eventName`**    | <code>'progress'</code>                                                          |
| **`listenerFunc`** | <code>(progress: <a href="#progressstatus">ProgressStatus</a>) =&gt; void</code> |

**Returns:** <code>Promise&lt;<a href="#pluginlistenerhandle">PluginListenerHandle</a>&gt;</code>

**Since:** 1.0.0

--------------------


### removeAllListeners()

```typescript
removeAllListeners() => Promise<void>
```

このプラグインのリスナーをすべて削除します。

**Since:** 1.0.0

--------------------


### Interfaces


#### DownloadFileResult

| Prop       | Type                | Description                                                          | Since |
| ---------- | ------------------- | -------------------------------------------------------------------- | ----- |
| **`path`** | <code>string</code> | ファイルのダウンロード先のパス。                                 | 1.0.0 |
| **`blob`** | <code>Blob</code>   | ダウンロードしたファイルの Blob データ。Web でのみ利用できます。 | 1.0.0 |


#### DownloadFileOptions

| Prop                        | Type                                                | Description                                                                                                                                                                                                                                                                 | Since |
| --------------------------- | --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| **`url`**                   | <code>string</code>                                 | ダウンロード元の URL。                                                                                                                                                                                                                                          | 1.0.0 |
| **`path`**                  | <code>string</code>                                 | ダウンロードしたファイルの保存先を示すフルパス。`@capacitor/filesystem` などのプラグインで取得できます。                                                                                                                                   | 1.0.0 |
| **`progress`**              | <code>boolean</code>                                | `true` にすると、チャンクを受信するたびに進捗イベントが発生します。詳しくは addListener() を参照してください。Android と iOS では処理の遅延を防ぐため、通知間隔は最短 100 ミリ秒です。デフォルトは `false` です。                                                                      | 1.0.0 |
| **`method`**                | <code>string</code>                                 | HTTP メソッド。デフォルトは GET です。                                                                                                                                                                                                                            | 1.0.0 |
| **`params`**                | <code><a href="#httpparams">HttpParams</a></code>   | リクエストに追加する URL パラメーター。<a href="#httpparams">`HttpParams`</a> は `@capacitor/core` のインターフェースです。                                                                                                                                                | 1.0.0 |
| **`headers`**               | <code><a href="#httpheaders">HttpHeaders</a></code> | リクエストとともに送信する HTTP ヘッダー。<a href="#httpheaders">`HttpHeaders`</a> は `@capacitor/core` のインターフェースです。                                                                                                                                        | 1.0.0 |
| **`readTimeout`**           | <code>number</code>                                 | 次のデータを受信するまでの待ち時間（ミリ秒）。データを受信するたびにリセットされます。デフォルトは 60,000 ミリ秒（1 分）です。Web では利用できません。                                                                                                           | 1.0.0 |
| **`connectTimeout`**        | <code>number</code>                                 | 初回接続の待ち時間（ミリ秒）。デフォルトは 60,000 ミリ秒（1 分）です。iOS では `connectTimeout` と `readTimeout` を区別せず、`connectTimeout`、`readTimeout`、デフォルト値の順に最初に指定された値を使用します。 | 1.0.0 |
| **`disableRedirects`**      | <code>boolean</code>                                | HTTP の自動リダイレクトを無効にするかどうか。                                                                                                                                                                                                                    | 1.0.0 |
| **`shouldEncodeUrlParams`** | <code>boolean</code>                                | URL をエンコードしたくない場合（すでにエンコード済みの場合や Azure、Firebase でのテストなど）に指定します。デフォルトは `true` です。Web では利用できません。                                                                                                        | 1.0.0 |


#### HttpParams


#### HttpHeaders


#### UploadFileResult

| Prop               | Type                                    | Description                                            | Since |
| ------------------ | --------------------------------------- | ------------------------------------------------------ | ----- |
| **`bytesSent`**    | <code>number</code>                     | アップロードした合計バイト数。                         | 1.0.0 |
| **`responseCode`** | <code>string</code>                     | アップロードに対する HTTP レスポンスコード。                      | 1.0.0 |
| **`response`**     | <code>string</code>                     | アップロードに対する HTTP レスポンスの本文（取得できた場合）。    | 1.0.0 |
| **`headers`**      | <code>{ [key: string]: string; }</code> | アップロードに対する HTTP レスポンスのヘッダー（取得できた場合）。 | 1.0.0 |


#### UploadFileOptions

| Prop                        | Type                                                | Description                                                                                                                                                                                                                                                                                                                                                                    | Since |
| --------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----- |
| **`url`**                   | <code>string</code>                                 | アップロード先の URL。                                                                                                                                                                                                                                                                                                                                                 | 1.0.0 |
| **`path`**                  | <code>string</code>                                 | アップロードするファイルのフルパス。`@capacitor/filesystem` などのプラグインで取得できます。                                                                                                                                                                                                                                                           | 1.0.0 |
| **`blob`**                  | <code>Blob</code>                                   | アップロードする Blob データ。指定すると path より優先されます。Web でのみ利用できます。                                                                                                                                                                                                                                                                                 | 1.0.0 |
| **`chunkedMode`**           | <code>boolean</code>                                | データをチャンク単位でストリーミング送信するかどうか。Web では利用できません。`chunkedMode` が `true` の場合は `Content-Type: multipart/form-data` を使用するため、サーバーによってはアップロードに失敗します。サーバーが生のストリーム（`application/octet-stream` など）を想定している場合は、`headers` で `Content-Type` を明示してください。 | 1.0.0 |
| **`mimeType`**              | <code>string</code>                                 | アップロードするデータの MIME タイプ。「Content-Type」ヘッダーを指定していない場合のみ使用します。                                                                                                                                                                                                                                                                                          | 1.0.0 |
| **`fileKey`**               | <code>string</code>                                 | フォーム要素の種類。デフォルトは "file" です。「Content-Type」ヘッダーを指定していない場合のみ使用します。                                                                                                                                                                                                                                                                       | 1.0.0 |
| **`progress`**              | <code>boolean</code>                                | `true` にすると、チャンクを受信するたびに進捗イベントが発生します。詳しくは addListener() を参照してください。Android と iOS では処理の遅延を防ぐため、通知間隔は最短 100 ミリ秒です。デフォルトは `false` です。                                                                                                                                                                         | 1.0.0 |
| **`method`**                | <code>string</code>                                 | HTTP メソッド。デフォルトは POST です。                                                                                                                                                                                                                                                                                                                              | 1.0.0 |
| **`params`**                | <code><a href="#httpparams">HttpParams</a></code>   | リクエストに追加する URL パラメーター。<a href="#httpparams">`HttpParams`</a> は `@capacitor/core` のインターフェースです。                                                                                                                                                                                                                                                   | 1.0.0 |
| **`headers`**               | <code><a href="#httpheaders">HttpHeaders</a></code> | リクエストとともに送信する HTTP ヘッダー。<a href="#httpheaders">`HttpHeaders`</a> は `@capacitor/core` のインターフェースです。                                                                                                                                                                                                                                           | 1.0.0 |
| **`readTimeout`**           | <code>number</code>                                 | 次のデータを受信するまでの待ち時間（ミリ秒）。データを受信するたびにリセットされます。デフォルトは 60,000 ミリ秒（1 分）です。Web では利用できません。                                                                                                                                                                                                              | 1.0.0 |
| **`connectTimeout`**        | <code>number</code>                                 | 初回接続の待ち時間（ミリ秒）。デフォルトは 60,000 ミリ秒（1 分）です。Web では利用できません。iOS では `connectTimeout` と `readTimeout` を区別せず、`connectTimeout`、`readTimeout`、デフォルト値の順に使用します。                                                                              | 1.0.0 |
| **`disableRedirects`**      | <code>boolean</code>                                | HTTP の自動リダイレクトを無効にするかどうか。Web では利用できません。                                                                                                                                                                                                                                                                                                | 1.0.0 |
| **`shouldEncodeUrlParams`** | <code>boolean</code>                                | URL をエンコードしたくない場合（すでにエンコード済みの場合や Azure、Firebase でのテストなど）に指定します。デフォルトは `true` です。Web では利用できません。                                                                                                                                                                                                           | 1.0.0 |


#### PluginListenerHandle

| Prop         | Type                                      |
| ------------ | ----------------------------------------- |
| **`remove`** | <code>() =&gt; Promise&lt;void&gt;</code> |


#### ProgressStatus

| Prop                   | Type                                | Description                                                                                                                         | Since |
| ---------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----- |
| **`type`**             | <code>'download' \| 'upload'</code> | 転送の種類（ダウンロードまたはアップロード）。                                                                                | 1.0.0 |
| **`url`**              | <code>string</code>                 | 転送するファイルの URL。                                                              | 1.0.0 |
| **`bytes`**            | <code>number</code>                 | 転送済みのバイト数。                                                                                             | 1.0.0 |
| **`contentLength`**    | <code>number</code>                 | 転送するファイルの合計バイト数。                                                                        | 1.0.0 |
| **`lengthComputable`** | <code>boolean</code>                | contentLength の値が有効かどうか。合計バイト数を取得できない場合があります。 | 1.0.0 |


#### FileTransferError

| Prop             | Type                                    | Description                                                                             | Since |
| ---------------- | --------------------------------------- | --------------------------------------------------------------------------------------- | ----- |
| **`code`**       | <code>string</code>                     | エラーを識別するコード（OS-PLUG-FLTR-XXXX）。                                           | 1.0.0 |
| **`message`**    | <code>string</code>                     | エラーの内容を示すメッセージ。                                                    | 1.0.0 |
| **`source`**     | <code>string</code>                     | 転送元。ダウンロード時は URL、アップロード時はファイルパスです。 | 1.0.0 |
| **`target`**     | <code>string</code>                     | 転送先。ダウンロード時はファイルパス、アップロード時は URL です。  | 1.0.0 |
| **`httpStatus`** | <code>number</code>                     | サーバーが返した HTTP ステータスコード（取得できた場合）。                                  | 1.0.0 |
| **`headers`**    | <code>{ [key: string]: string; }</code> | サーバーが返した HTTP レスポンスヘッダー（取得できた場合）。                                    | 1.0.0 |
| **`body`**       | <code>string</code>                     | サーバーが返した HTTP エラーレスポンスの本文（取得できた場合）。                                 | 1.0.0 |
| **`exception`**  | <code>string</code>                     | ネイティブ側で発生した例外のメッセージ（取得できた場合）。                                  | 1.0.0 |

</docgen-api>

### Errors
iOS、Android、Web では、エラーの内容に応じて次のコードが返されます。

| Error code        | Platform(s)       | Description                      |
|-------------------|-------------------|----------------------------------|
| OS-PLUG-FLTR-0004 | Android, iOS      | メソッドの引数が無効です。 |
| OS-PLUG-FLTR-0005 | Android, iOS      | サーバーの URL が無効または空です。 |
| OS-PLUG-FLTR-0006 | Android, iOS      | ユーザーが権限の要求を拒否したため、操作を実行できません。 |
| OS-PLUG-FLTR-0007 | Android, iOS      | ファイルが存在しないため、操作に失敗しました。 |
| OS-PLUG-FLTR-0008 | Android, iOS, Web | サーバーに接続できませんでした。 |
| OS-PLUG-FLTR-0009 | Android, iOS      | サーバーが HTTP 304（Not Modified）を返しました。これを避けるには、HTTP キャッシュ関連のヘッダーを確認してください。 |
| OS-PLUG-FLTR-0010 | Android, iOS      | サーバーが HTTP エラーステータスコードを返しました。 |
| OS-PLUG-FLTR-0011 | Android, iOS, Web | 操作に失敗しました（汎用エラー）。 |

アプリでエラーを処理するときは、エラーコードから原因を特定できます。エラーオブジェクトには通常、次のような追加情報が含まれます。

- `code`: エラーコード（上の表を参照）
- `message`: エラーの内容を説明するメッセージ
- `source`: 転送元のファイルパスまたは URL
- `target`: 転送先のファイルパスまたは URL
- `httpStatus`: HTTP ステータスコード（HTTP エラーの場合）
- `body`: レスポンス本文（HTTP エラーの場合）
- `headers`: レスポンスヘッダー（HTTP エラーの場合）
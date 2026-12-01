---
title: Health Fitness Capacitor プラグイン API
description: 健康・フィットネスアプリから Android の Health Connect と Apple の HealthKit のデータにアクセスできます。
custom_edit_url: https://github.com/ionic-team/capacitor-health-fitness/blob/main/README.md
editApiUrl: https://github.com/ionic-team/capacitor-health-fitness/blob/main/src/definitions.ts
sidebar_label: Health Fitness
---

# @capacitor/health-fitness

健康・フィットネスアプリから Android の Health Connect と Apple の HealthKit のデータにアクセスできます。Web では使用できません。

## Install

npm を使用する場合

```bash
npm install @capacitor/health-fitness
```

yarn を使用する場合

```bash
yarn add @capacitor/health-fitness
```

ネイティブファイルを同期します。

```bash
npx cap sync
```

## iOS

アプリの `Info.plist` に以下の項目を宣言してください。
プラグインからホストアプリにこれらの項目を設定することはできません。

```xml
<key>NSHealthShareUsageDescription</key>
<string>健康データを共有するために使用します</string>
<key>NSHealthUpdateUsageDescription</key>
<string>健康データを使用するために必要です</string>
<key>UIBackgroundModes</key>
<array>
  <string>fetch</string>
  <string>processing</string>
</array>
<key>BGTaskSchedulerPermittedIdentifiers</key>
<array>
  <string>com.outsystems.health.default</string>
</array>
```

- `NSHealthShareUsageDescription` / `NSHealthUpdateUsageDescription` は、
  読み取り・書き込み権限を要求する際に HealthKit がユーザーに表示するメッセージです。
- `UIBackgroundModes`（`fetch`、`processing`）と
  `BGTaskSchedulerPermittedIdentifiers` は、`setBackgroundJob` で
  バックグラウンドジョブを実行するために必要です。

アプリのターゲットで **HealthKit** の capability を有効にし、Debug と Release の両方で
次の entitlement を `true` に設定してください。

- `com.apple.developer.healthkit` は、HealthKit にアクセスするために
  必要な基本 entitlement です。
- `com.apple.developer.healthkit.background-delivery` は、
  `setBackgroundJob` のバックグラウンドジョブ機能に必要です。
- `com.apple.developer.healthkit.recalibrate-estimates` は、`WALKING_SPEED` や最大酸素摂取量（VO2 max）など、
  HealthKit が端末上で推定する値を読み書きするために必要です。

`com.apple.developer.healthkit.access` には空の配列を設定します。
この配列には標準の型以外に使用する制限付き HealthKit 型を列挙しますが、
このプラグインはそのような型を使用しません。

Xcode での iOS の権限設定については、[iOS ガイド](https://capacitorjs.com/docs/ios)の [`Info.plist` の設定](https://capacitorjs.com/docs/ios/configuration#configuring-infoplist)を参照してください。

## Android

このプラグインには `capacitor:sync:after` フック
（`hooks/capacitorCopyHealthFitnessConfigs.js`）が含まれています。
`npx cap sync` を実行するたびに、生成済みの
`android/app/src/main/AndroidManifest.xml` を更新し、
アプリに必要な Health Connect 権限を宣言します。Health Connect の権限は、
Capacitor の `plugins.<Name>` 設定値のように実行時に読み取って要求することはできず、
ビルド時点でマニフェストに宣言されている必要があります。そのため
`getConfig()` の代わりに同期時のフックを使用します。

### 権限の宣言

アプリの `android/app/` と同じ階層に、`android/healthfitness.config.json` を作成します。

```json
{
  "permissions": {
    "HEART_RATE": "Read",
    "STEPS": "ReadWrite",
    "WEIGHT": "Write",
    "HEIGHT": "Read",
    "CALORIES_BURNED": "Read",
    "SLEEP": "Read",
    "BLOOD_PRESSURE": "Read",
    "BLOOD_GLUCOSE": "Read",
    "BODY_FAT_PERCENTAGE": "Read",
    "BASAL_METABOLIC_RATE": "Read",
    "WALKING_SPEED": "Read",
    "DISTANCE": "Read",
    "OXYGEN_SATURATION": "Read",
    "BODY_TEMPERATURE": "Read"
  },
  "groupPermissions": {
    "ALL_VARIABLES": "ReadWrite",
    "FITNESS_VARIABLES": "Read",
    "HEALTH_VARIABLES": "Read",
    "PROFILE_VARIABLES": "Read"
  }
}
```

各値には `Read`、`Write`、`ReadWrite` のいずれかを指定します。大文字・小文字の区別は
`requestHealthPermissions` の `AccessType` の値
（`READ`、`WRITE`、`READWRITE`）と異なります。このファイルを読み取るのは
実行時のネイティブプラグインではなく、同期時のフックです。
各キーは省略できます。アプリで実際に使用する権限だけを宣言してください。
`healthfitness.config.json` が存在しないか、中にキーが1つもない場合、
フックは **すべての** Health Connect 権限を宣言します。
これは権限を個別設定できなかった旧版と同じ動作です。設定を省略してもアプリは動作しますが、
アプリで使わない権限まで宣言されます。

### バックグラウンドジョブと履歴の読み取り権限

さらに2つの権限グループがデフォルトで有効です。
`android/healthfitness.config.json` のトップレベルに以下のフラグを設定すると無効にできます。

```json
{
  "disableBackgroundJobs": false,
  "disableReadHealthDataHistory": false
}
```

- `disableBackgroundJobs: true` を設定すると、`READ_HEALTH_DATA_IN_BACKGROUND`、
  `POST_NOTIFICATIONS`、`ACTIVITY_RECOGNITION`（プラットフォーム版と Google
  Play Services 版の両方）、`FOREGROUND_SERVICE`、
  `FOREGROUND_SERVICE_HEALTH`、`HIGH_SAMPLING_RATE_SENSORS`、
  `SCHEDULE_EXACT_ALARM`、つまり `setBackgroundJob` に必要なすべての権限を省略します。
- `disableReadHealthDataHistory: true` を設定すると、`READ_HEALTH_DATA_HISTORY` を省略します。
  この権限があると、Health Connect の初回権限付与日から30日より前のデータを読み取れます。

### バックグラウンド通知の内容

`setBackgroundJob` のフォアグラウンド通知のタイトルと説明は、
アプリの `res/values/strings.xml` の `background_notification_title` と
`background_notification_description` から読み取ります。読み取りはジョブを設定したときだけでなく、
プラグインの読み込み時（アプリ起動時）に毎回行われます。
このため、値が欠けていると機能を使用する前にアプリが起動時にクラッシュします。
値がなければ、フックが両方にデフォルト値を設定します。次のように
`android/healthfitness.config.json` で上書きできます。

```json
{
  "backgroundNotificationTitle": "Health & Fitness",
  "backgroundNotificationDescription": "健康・フィットネスデータをバックグラウンドで監視しています。"
}
```

### Privacy policy URL

これらの権限を要求するアプリには、Health Connect のプライバシーポリシー URL が必要です。
設定していないと `requestHealthPermissions()` は失敗します。
Health Connect は自身の権限画面から URL をブラウザーで直接開くため、
外部からアクセスできる実在の `https://` URL を指定してください。同梱のローカルファイルは使用できません。
最も簡単な設定方法は、次のファイルに直接指定することです。
`android/healthfitness.config.json`:

```json
{
  "privacyPolicyUrl": "https://example.com/privacy-policy"
}
```

`privacyPolicyUrl` を設定しない場合、フックは
`capacitor.config.json` の `server.url` と固定のファイル名 `HealthConnect_PrivacyPolicy.txt` から
URL を組み立てます。この方式を使えるのは、リモートサーバーから Web コンテンツを配信し、
そこに同ファイルを配置している場合だけです。アプリの `webDir` 内の `HealthConnect_PrivacyPolicy.txt` は、
`cap sync` によって `android/app/src/main/assets/public/` に
コピーされます。多くの Capacitor アプリでは
Web アセットをローカルに同梱し、`server.url` を設定していません。
その場合、この方法で有効な URL は得られないため、
`privacyPolicyUrl` を直接指定してください。

いずれの方法でも、`strings.xml` に空でない `privacy_policy_url` がすでに存在する場合
（別のビルド工程で設定する場合など）、フックはその値を保持します。

## Examples

以下のすべてのメソッドは、プラグイン付属の
[`example-app`](https://github.com/ionic-team/capacitor-health-fitness/tree/main/example-app)
で使用しています。以下の例は、このアプリから抜粋したものです。各オプションオブジェクトは
プレーンオブジェクトであり、各フィールドの値には型付きのデータを直接渡さず、
JSON にエンコードした文字列を渡します。

### 権限のリクエスト

ほかのメソッドを使用する前に呼び出します。`allVariables`、`fitnessVariables`、
`healthVariables`、`profileVariables`、`workoutVariables` には、それぞれ
JSON にエンコードした `{ IsActive, AccessType }`（`AccessType` は `READ`、
`WRITE`、`READWRITE`）を渡し、用途ごとに変数を指定します。

- **フィットネス:** `STEPS`、`CALORIES_BURNED`、`DISTANCE`、`WALKING_SPEED`
- **健康:** `HEART_RATE`、`SLEEP`、`BLOOD_PRESSURE`、`BLOOD_GLUCOSE`、
  `OXYGEN_SATURATION`, `BODY_TEMPERATURE`
- **プロフィール:** `WEIGHT`、`HEIGHT`、`BODY_FAT_PERCENTAGE`、
  `BASAL_METABOLIC_RATE`
- **ワークアウト**（iOS のみ）: HealthKit のワークアウト型。`getWorkoutData()` に必要です。

`allVariables` の `IsActive` を `true` にすると、すべての変数の権限をまとめて要求します。
iOS ではワークアウトも含みます。ワークアウトへのアクセスだけを要求するには
`workoutVariables` を単独で使用します。変数を個別に指定するには
`customPermissions` を使用します。例:
`[{"Variable":"STEPS","AccessType":"READ"}]`.

```typescript
import { HealthFitness } from '@capacitor/health-fitness';

await HealthFitness.requestHealthPermissions({
  customPermissions: '[]',
  allVariables: JSON.stringify({ IsActive: true, AccessType: 'READWRITE' }),
  fitnessVariables: JSON.stringify({ IsActive: false, AccessType: 'READWRITE' }),
  healthVariables: JSON.stringify({ IsActive: false, AccessType: 'READWRITE' }),
  profileVariables: JSON.stringify({ IsActive: false, AccessType: 'READWRITE' }),
  workoutVariables: JSON.stringify({ IsActive: false, AccessType: 'READWRITE' }), // allVariables の対象に含まれます
});
```

### データの取得

`getData()` は詳細クエリを実行します。指定した期間内の1つの変数（例: `STEPS`）を読み取り、
時間単位（例: 1日ごと）にまとめ、
各区間の値を指定した演算（例: `SUM`）で集計します。
次の例では、直近7日間の歩数の合計を日別に取得します。

```typescript
import { HealthFitness } from '@capacitor/health-fitness';

// 日付文字列にミリ秒を含めないでください。ネイティブの日付パーサーが受け付けるのは
// "yyyy-MM-dd'T'HH:mm:ssZ" 形式のみなので、toISOString() の結果から
// 秒の小数部分を削除します。
const isoDate = (d: Date) => d.toISOString().split('.')[0] + 'Z';
const sevenDaysAgo = new Date(Date.now() - 7 * 24 * 60 * 60 * 1000);
const tomorrow = new Date(Date.now() + 24 * 60 * 60 * 1000);

const { results } = await HealthFitness.getData({
  parameters: JSON.stringify({
    Variable: 'STEPS',
    StartDate: isoDate(sevenDaysAgo),
    EndDate: isoDate(tomorrow),
    TimeUnit: 'DAY',
    OperationType: 'SUM',
    TimeUnitLength: 1,
    AdvancedQueryReturnType: 'ALL_DATA',
    AdvancedQueryResultType: 'RAW_DATA',
  }),
});

// results 自体も JSON にエンコードされた文字列です。
console.log(JSON.parse(results ?? '[]'));
```

### データの書き込み

Android で書き込めるのはプロフィール変数（`WEIGHT`、`HEIGHT`、
`BODY_FAT_PERCENTAGE`、`BASAL_METABOLIC_RATE`）だけです。iOS では、
`SLEEP` などのカテゴリ型を除くほとんどの変数に書き込めます。

```typescript
import { HealthFitness } from '@capacitor/health-fitness';

await HealthFitness.writeData({ variable: 'WEIGHT', value: 75 });
```

### 最後に記録した値の取得

```typescript
import { HealthFitness } from '@capacitor/health-fitness';

const { results } = await HealthFitness.getLastRecord({ variable: 'STEPS' });
```

### ワークアウトデータの取得（iOS のみ）

```typescript
import { HealthFitness } from '@capacitor/health-fitness';

const isoDate = (d: Date) => d.toISOString().split('.')[0] + 'Z';

const { results } = await HealthFitness.getWorkoutData({
  parameters: JSON.stringify({
    WorkoutTypeVariables: [],
    StartDate: isoDate(new Date(Date.now() - 7 * 24 * 60 * 60 * 1000)),
    EndDate: isoDate(new Date(Date.now() + 24 * 60 * 60 * 1000)),
  }),
});
```

### Background jobs

バックグラウンドジョブは1つの変数を監視し、
条件を満たすとローカル通知を送信します。たとえば、1日の歩数が
100歩を超えた時点でユーザーに通知できます。`JobFrequency` と `TimeUnit` は
条件を確認する間隔を指定します。`NotificationFrequency` は、
条件を満たした後に通知を再送できる間隔を指定します。

```typescript
import { HealthFitness } from '@capacitor/health-fitness';

await HealthFitness.setBackgroundJob({
  parameters: JSON.stringify({
    Variable: 'STEPS',
    TimeUnit: 'DAY',
    TimeUnitGrouping: 1,
    NotificationFrequency: 'DAY',
    NotificationFrequencyGrouping: 1,
    JobFrequency: 'DAY',
    Condition: 'HIGHER',
    Value: 100,
    NotificationHeader: '目標を達成しました！',
    NotificationBody: "今日の歩数が100歩を超えました。",
  }),
});
```

既存のバックグラウンドジョブをすべて取得します。

```typescript
const { jobs } = await HealthFitness.listBackgroundJobs();
const parsedJobs = JSON.parse(jobs);
console.log(parsedJobs);
```

ジョブの `id` を指定して更新または削除します。

```typescript
const jobId = parsedJobs[0].id;

await HealthFitness.updateBackgroundJob({
  parameters: JSON.stringify({
    Id: jobId,
    NotificationFrequency: 'DAY',
    NotificationFrequencyGrouping: 1,
    Condition: 'HIGHER',
    Value: 100,
    NotificationHeader: '目標を達成しました！',
    NotificationBody: "今日の歩数が100歩を超えました。",
    IsActive: 'true',
  }),
});

await HealthFitness.deleteBackgroundJob({ id: jobId });
```

### Health Connect との接続解除と起動（Android のみ）

```typescript
import { HealthFitness } from '@capacitor/health-fitness';

await HealthFitness.disconnectFromHealthConnect();
await HealthFitness.openHealthConnect();
```

## API

<docgen-index>

* [`requestHealthPermissions(...)`](#requesthealthpermissions)
* [`getData(...)`](#getdata)
* [`getWorkoutData(...)`](#getworkoutdata)
* [`writeData(...)`](#writedata)
* [`getLastRecord(...)`](#getlastrecord)
* [`setBackgroundJob(...)`](#setbackgroundjob)
* [`deleteBackgroundJob(...)`](#deletebackgroundjob)
* [`listBackgroundJobs()`](#listbackgroundjobs)
* [`updateBackgroundJob(...)`](#updatebackgroundjob)
* [`disconnectFromHealthConnect()`](#disconnectfromhealthconnect)
* [`openHealthConnect()`](#openhealthconnect)
* [Interfaces](#interfaces)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

### requestHealthPermissions(...)

```typescript
requestHealthPermissions(options: RequestHealthPermissionsOptions) => Promise<void>
```

指定された HealthKit / Health Connect の権限を要求します。

| Param         | Type                                                                                        |
| ------------- | ------------------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#requesthealthpermissionsoptions">RequestHealthPermissionsOptions</a></code> |

**Since:** 1.0.0

--------------------


### getData(...)

```typescript
getData(options: AdvancedQueryOptions) => Promise<AdvancedQueryResult>
```

指定期間の健康・フィットネス変数について詳細クエリを実行します。

| Param         | Type                                                                  |
| ------------- | --------------------------------------------------------------------- |
| **`options`** | <code><a href="#advancedqueryoptions">AdvancedQueryOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#advancedqueryresult">AdvancedQueryResult</a>&gt;</code>

**Since:** 1.0.0

--------------------


### getWorkoutData(...)

```typescript
getWorkoutData(options: WorkoutAdvancedQueryOptions) => Promise<WorkoutAdvancedQueryResult>
```

指定期間のワークアウトデータについて詳細クエリを実行します。

iOS 専用です。Android のネイティブライブラリにはワークアウト専用の
クエリがなく、このメソッドは実装されていません。Android で呼び出すと
Capacitor 標準の `UNIMPLEMENTED` エラーが返ります。

| Param         | Type                                                                                |
| ------------- | ----------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#workoutadvancedqueryoptions">WorkoutAdvancedQueryOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#workoutadvancedqueryresult">WorkoutAdvancedQueryResult</a>&gt;</code>

**Since:** 1.0.0

--------------------


### writeData(...)

```typescript
writeData(options: WriteDataOptions) => Promise<void>
```

健康・フィットネス変数に値を書き込みます。

| Param         | Type                                                          |
| ------------- | ------------------------------------------------------------- |
| **`options`** | <code><a href="#writedataoptions">WriteDataOptions</a></code> |

**Since:** 1.0.0

--------------------


### getLastRecord(...)

```typescript
getLastRecord(options: GetLastRecordOptions) => Promise<AdvancedQueryResult>
```

指定した変数の直近の記録値を取得します。

| Param         | Type                                                                  |
| ------------- | --------------------------------------------------------------------- |
| **`options`** | <code><a href="#getlastrecordoptions">GetLastRecordOptions</a></code> |

**Returns:** <code>Promise&lt;<a href="#advancedqueryresult">AdvancedQueryResult</a>&gt;</code>

**Since:** 1.0.0

--------------------


### setBackgroundJob(...)

```typescript
setBackgroundJob(options: SetBackgroundJobOptions) => Promise<void>
```

変数を監視し、条件を満たすと通知するバックグラウンドジョブを作成します。

| Param         | Type                                                                        |
| ------------- | --------------------------------------------------------------------------- |
| **`options`** | <code><a href="#setbackgroundjoboptions">SetBackgroundJobOptions</a></code> |

**Since:** 1.0.0

--------------------


### deleteBackgroundJob(...)

```typescript
deleteBackgroundJob(options: DeleteBackgroundJobOptions) => Promise<void>
```

ID を指定してバックグラウンドジョブを削除します。

| Param         | Type                                                                              |
| ------------- | --------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#deletebackgroundjoboptions">DeleteBackgroundJobOptions</a></code> |

**Since:** 1.0.0

--------------------


### listBackgroundJobs()

```typescript
listBackgroundJobs() => Promise<ListBackgroundJobsResult>
```

既存のバックグラウンドジョブをすべて取得します。

**Returns:** <code>Promise&lt;<a href="#listbackgroundjobsresult">ListBackgroundJobsResult</a>&gt;</code>

**Since:** 1.0.0

--------------------


### updateBackgroundJob(...)

```typescript
updateBackgroundJob(options: UpdateBackgroundJobOptions) => Promise<void>
```

既存のバックグラウンドジョブのパラメーターを更新します。

| Param         | Type                                                                              |
| ------------- | --------------------------------------------------------------------------------- |
| **`options`** | <code><a href="#updatebackgroundjoboptions">UpdateBackgroundJobOptions</a></code> |

**Since:** 1.0.0

--------------------


### disconnectFromHealthConnect()

```typescript
disconnectFromHealthConnect() => Promise<void>
```

アプリに付与された Health Connect 権限をすべて取り消します。

Android 専用です。HealthKit にはアプリが自分のアクセス権限を取り消す API がありません。

**Since:** 1.0.0

--------------------


### openHealthConnect()

```typescript
openHealthConnect() => Promise<void>
```

Health Connect アプリを開きます。インストールされていない場合は失敗します。

Android 専用です。HealthKit には、Health Connect のように単独で開けるアプリはありません。

**Since:** 1.0.0

--------------------


### Interfaces


#### RequestHealthPermissionsOptions

| Prop                    | Type                | Description                                                                                                                                                                                                                                                                                                                          |
| ----------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`customPermissions`** | <code>string</code> | 変数ごとの権限指定を配列にし、JSON にエンコードした文字列（例: `[{"Variable":"STEPS","AccessType":"READ"}]`）。下記のグループに含まれない変数の権限を要求する場合や、グループの代わりに個別指定する場合に使用します。`AccessType` は `READ`、`WRITE`、`READWRITE` のいずれかです。                                      |
| **`allVariables`**      | <code>string</code> | JSON エンコードした文字列: `{"IsActive": boolean, "AccessType": "READ" \| "WRITE" \| "READWRITE"}`。`IsActive` が `true` の場合、対応するすべての健康・フィットネス変数に指定のアクセス権限を要求します。                                                                                                                             |
| **`fitnessVariables`**  | <code>string</code> | JSON エンコードした文字列: `{"IsActive": boolean, "AccessType": "READ" \| "WRITE" \| "READWRITE"}`。フィットネス変数グループ（`STEPS`、`CALORIES_BURNED`、`DISTANCE`、`WALKING_SPEED`）が対象です。                                                                                                                                          |
| **`healthVariables`**   | <code>string</code> | JSON エンコードした文字列: `{"IsActive": boolean, "AccessType": "READ" \| "WRITE" \| "READWRITE"}`。健康変数グループ（`HEART_RATE`、`SLEEP`、`BLOOD_PRESSURE`、`BLOOD_GLUCOSE`、`OXYGEN_SATURATION`、`BODY_TEMPERATURE`）が対象です。iOS では、Android に相当する変数がない食事由来の水分摂取量と摂取エネルギーも含みます。 |
| **`profileVariables`**  | <code>string</code> | JSON エンコードした文字列: `{"IsActive": boolean, "AccessType": "READ" \| "WRITE" \| "READWRITE"}`。プロフィール変数グループ（`WEIGHT`、`HEIGHT`、`BODY_FAT_PERCENTAGE`、`BASAL_METABOLIC_RATE`）が対象です。                                                                                                                                |
| **`workoutVariables`**  | <code>string</code> | JSON エンコードした文字列: `{"IsActive": boolean, "AccessType": "READ" \| "WRITE" \| "READWRITE"}`。`getWorkoutData()` に必要な HealthKit のワークアウト型へのアクセスを要求します。iOS 専用です。Android では `getWorkoutData()` をサポートせず、このフィールドは読み取られません。                                                 |


#### AdvancedQueryResult

| Prop                   | Type                                            | Description                                                                                                                                                                                                                                    |
| ---------------------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`results`**          | <code>string</code>                             | 生の結果ブロックを含む JSON 文字列。                                                                                                                                                                                          |
| **`resultDataPoints`** | <code>string</code>                             | グラフに使用できるアクセラレーターデータ点を含む JSON 文字列。                                                                                                                                                                            |
| **`warning`**          | <code>{ code: string; message: string; }</code> | Android で `getData()` の `TimeUnit` が `MILLISECONDS` または `SECONDS` のときのみ含まれます。Health Connect ではいずれも非推奨のため、クエリは自動的に `TimeUnit: 'MINUTE'` で実行されます。`code` は `OS-PLUG-HLFT-0405` です。 |


#### AdvancedQueryOptions

| Prop             | Type                | Description                                                                                                                                                                                                                                  |
| ---------------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`parameters`** | <code>string</code> | クエリの全パラメーター（variable、startDate、endDate、timeUnit、operationType、timeUnitLength、advancedQueryReturnType、advancedQueryResultType）を1つのオブジェクトとしてシリアライズした JSON 文字列です。 |


#### WorkoutAdvancedQueryResult

| Prop          | Type                | Description                                           |
| ------------- | ------------------- | ----------------------------------------------------- |
| **`results`** | <code>string</code> | 生の結果ブロックを含む JSON 文字列。 |


#### WorkoutAdvancedQueryOptions

| Prop             | Type                | Description                                                                                                                                    |
| ---------------- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **`parameters`** | <code>string</code> | ワークアウトクエリの全パラメーター（workoutTypeVariables、startDate、endDate）を1つのオブジェクトとしてシリアライズした JSON 文字列です。 |


#### WriteDataOptions

| Prop           | Type                | Description                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------------- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`variable`** | <code>string</code> | 書き込み先の健康・フィットネス変数。Android はプロフィール変数（`WEIGHT`、`HEIGHT`、`BODY_FAT_PERCENTAGE`、`BASAL_METABOLIC_RATE`）のみ対応し、それ以外は「not a profile variable」エラーになります。iOS はプロフィール変数や大半の健康・フィットネス変数など、HealthKit が数量として扱う変数に対応します。`SLEEP` などのカテゴリ型は対象外です。 |
| **`value`**    | <code>number</code> | 変数固有の単位で指定する書き込み値（例: `WEIGHT` は kg）。                                                                                                                                                                                                                                                                                                                                        |


#### GetLastRecordOptions

| Prop           | Type                | Description                                        |
| -------------- | ------------------- | -------------------------------------------------- |
| **`variable`** | <code>string</code> | 読み取る健康・フィットネス変数（例: `STEPS`）。 |


#### SetBackgroundJobOptions

| Prop             | Type                | Description                                                                                                                                                                                                                                                             |
| ---------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`parameters`** | <code>string</code> | バックグラウンドジョブの全パラメーター（variable、timeUnit、timeUnitGrouping、notificationFrequency、notificationFrequencyGrouping、jobFrequency、condition、value、notificationHeader、notificationBody）を1つのオブジェクトとしてシリアライズした JSON 文字列です。 |


#### DeleteBackgroundJobOptions

| Prop     | Type                | Description                                           |
| -------- | ------------------- | ----------------------------------------------------- |
| **`id`** | <code>string</code> | `listBackgroundJobs()` で取得したバックグラウンドジョブの ID。 |


#### ListBackgroundJobsResult

| Prop       | Type                | Description                                                 |
| ---------- | ------------------- | ----------------------------------------------------------- |
| **`jobs`** | <code>string</code> | バックグラウンドジョブの一覧を含む JSON 文字列。 |


#### UpdateBackgroundJobOptions

| Prop             | Type                | Description                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ---------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`parameters`** | <code>string</code> | 更新パラメーター（id、notificationFrequency、notificationFrequencyGrouping、condition、value、notificationHeader、notificationBody、isActive）をまとめてシリアライズした JSON 文字列です。既存の Cordova プラグインの仕様に合わせ、ここでの `isActive` は文字列 `"true"` / `"false"` です。`requestHealthPermissions` の権限指定で使用する `IsActive` は真偽値です。 |

</docgen-api>
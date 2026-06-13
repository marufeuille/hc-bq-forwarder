# Health Connect → BigQuery Forwarder — 設計

> このリポジトリは Intervo（Wear OS インターバルタイマー）から派生した検討の成果。
> 新しい Claude セッションでは、まずこの DESIGN.md を読んでから着手すること。
> 着手依頼の例：「DESIGN.md を読んでスキャフォールドして。認証は ~/dev/intervo の
> functions と companion を参考実装にして」

## 目的
スマホの Health Connect に集まる健康データ（自前アプリ Intervo / Fitbit / 他アプリ）を、
生のまま BigQuery に転送する**個人用パイプライン**。変換・名寄せは後段（ELT）。

- 個人利用・当面非公開。**Play 審査は考慮不要**（ただし権限の実行時付与は必要）。
- データ所有者＝本人。健康データ（PII）が端末外へ出る点は承知のうえ。

## 方針（ELT）
- 生データを**忠実に着地**させ、正規化・名寄せ・重複排除・単位そろえは**下流(BQ)に寄せる**（可逆性重視）。
- Health Connect は多ソース集約点なので、取り込み時にスキーマを固定しない（schema-on-read）。
- アプリ側は「生を運ぶだけ」に徹する。

## 着地先
- まず **BigQuery の raw データセットに直行**（1行=1レコード＝ recordType + 値 + raw JSON + メタ）。
- 将来必要になれば GCS への不変退避（JSONL/日付パーティション）を追加。

## コンポーネント（この別リポジトリ内）
1. **Android アプリ（Kotlin, phone）**
   - Health Connect read 権限。`HealthConnectClient.getChanges(token)` で増分取得。
   - WorkManager で定期実行。取得レコードをバッチ POST。**削除イベント(tombstone)も転送**。
   - `changesToken` を永続化して継続。初回は `getChangesToken` で取得。
2. **ingestion（Firebase Functions もしくは Cloud Run）**
   - **汎用 raw 取り込み** → BQ raw テーブルへ**冪等 MERGE**。
   - Intervo の workout 専用エンドポイントとは別物（ジェネリックな raw 受け口）。
3. **BQ 変換（スケジュール SQL / dbt）**
   - raw → 名寄せ・重複排除済みの分析用テーブル。ソース優先度・単位そろえもここ。

## raw に必ず持たせる項目（後段の名寄せ・冪等化のため）
- `metadata.dataOrigin.packageName`（提供元アプリ＝Fitbit か自前か等の判別キー）
- `metadata.id` / `metadata.clientRecordId` / `metadata.lastModifiedTime`
- `recordType`（ExerciseSession, HeartRate, Steps など）
- レコード本体（JSON）、取り込み時刻（inserted_at）
- **自然キー = dataOrigin + id + lastModifiedTime** で MERGE（再送・再読でも重複しない）
- 削除は tombstone 行（または status 列）として表現し、下流モデルに反映できるように

## 権限（実行時付与が必要）
- `READ_*`（書き込みとは別。例：READ_EXERCISE, READ_HEART_RATE, READ_STEPS …）
- 30日超の履歴: `READ_HEALTH_DATA_HISTORY`
- バックグラウンド読み取り: `READ_HEALTH_DATA_IN_BACKGROUND`
- 権限要求は `PermissionController.createRequestPermissionResultContract()`。
- マニフェストに権限根拠の intent-filter（`androidx.health.ACTION_SHOW_PERMISSIONS_RATIONALE`）と
  Android 14+ 用の VIEW_PERMISSION_USAGE alias（HEALTH_PERMISSIONS）も宣言（Intervo companion 参照）。

## 認証
- Firebase Auth + App Check。**~/dev/intervo の `functions/` と `companion/` の実装を参考実装としてコピー**。
  - 参考: `companion/.../sync/FirebaseRequestAuthorizer.kt`, `BigQueryIngestClient.kt`,
    `functions/index.js`（verifyRequest / App Check / BQ MERGE / ensureTable）。

## ビルド基盤（Intervo を踏襲推奨）
- Kotlin 2.0.21 / AGP 8.9.1 / Gradle 8.13 / JDK 17。
- version catalog（gradle/libs.versions.toml）。
- Health Connect: `androidx.health.connect:connect-client:1.1.0-rc03`（AGP 8.9.1+ 必須）。
- GitHub Actions CI（assembleDebug + 可能なら unit test）。

## スコープ外（最初は作らない）
- GCS 退避（後から）
- 高度な名寄せロジック（まず raw を貯める。変換は別途）
- 複数ユーザー対応（個人利用）

## 出自メモ
Intervo 側は ExerciseClient で計測 → companion が Health Connect に
ExerciseSessionRecord + HeartRateRecord を書き込む（write 側、実装済み 1.6.0）。
本リポジトリはその **read 側**＝HC を読んで BQ に流す独立 forwarder。
```
[各アプリ] → Health Connect(スマホ) → [本forwarder: read+転送] → BQ raw → 変換 → 分析
```

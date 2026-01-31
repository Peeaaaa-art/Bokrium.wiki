<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

## Fly.io マシンの自動起動・停止スケジュール

### 概要

夜間（深夜1時〜朝8時）はアクセスが少ないため、全マシンを自動停止してコストを削減し、日中は常時起動してレスポンスを高速に保つ運用を GitHub Actions で実現しています。

### 運用スケジュール

| 時間帯              | 動作      | 目的                     |
| :--------------- | :------ | :--------------------- |
| **毎日 JST 01:00** | 全マシンを停止 | 夜間のコスト削減（CPU/RAM課金を停止） |
| **毎日 JST 08:00** | 全マシンを起動 | 日中のレスポンス高速化・安定稼働       |

### 仕組み

GitHub Actions の `cron` スケジュール機能を使い、Fly.io の `flyctl machine stop/start` コマンドを定時実行しています。

**ワークフローファイル**: `.github/workflows/fly_machines_schedule.yml`

```yaml
name: Fly Machines Schedule

on:
  schedule:
    - cron: '0 16 * * *' # 日本時間 01:00（UTC 16:00）
    - cron: '0 23 * * *' # 日本時間 08:00（UTC 23:00）
  workflow_dispatch: # 手動実行も可能

jobs:
  schedule_machines:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: superfly/flyctl-actions/setup-flyctl@master

      # 夜間：全マシン停止
      - name: Night Mode (stop all machines)
        if: github.event.schedule == '0 16 * * *' || github.event_name == 'workflow_dispatch'
        run: |
          IDS=$(flyctl machines list --app bokrium --json | jq -r '.[].id' | tr '\n' ' ')
          echo "Stopping machines: $IDS"
          flyctl machine stop $IDS --app bokrium
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}

      # 朝：全マシン起動
      - name: Day Mode (start all machines)
        if: github.event.schedule == '0 23 * * *'
        run: |
          IDS=$(flyctl machines list --app bokrium --json | jq -r '.[].id' | tr '\n' ' ')
          echo "Starting machines: $IDS"
          flyctl machine start $IDS --app bokrium
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```


### 必要な設定

#### 1. Fly.io API トークンの登録

GitHub リポジトリの **Settings → Secrets and variables → Actions** に以下のシークレットを追加してください。

- **Name**: `FLY_API_TOKEN`
- **Secret**: `fly auth token` コマンドで取得したトークン


#### 2. fly.toml の設定

自動停止・起動の機能を GitHub Actions 側で完全に制御するため、`fly.toml` では自動スケーリング機能をオフにしています。

```toml
[http_service]
  internal_port = 8080
  force_https = true
  auto_stop_machines = "off"   # 自動停止を無効化
  auto_start_machines = false  # 自動起動を無効化
  min_machines_running = 1     # デプロイ時の基準台数
  processes = ['app']
```


### 動作確認方法

#### 手動テスト

GitHub の **Actions** タブから、以下の手順で動作をテストできます。

1. `Fly Machines Schedule` ワークフローを選択
2. 「Run workflow」ボタンをクリック
3. 実行ログで `successfully stopped` または起動完了のメッセージを確認

#### 自動実行の確認

- **夜間停止**: 翌日の 01:00 以降、Actions タブで「Night Mode」ジョブが自動実行されていることを確認
- **朝の起動**: 同日の 08:00 以降、「Day Mode」ジョブが自動実行されていることを確認

Fly.io ダッシュボードの **Activity** ログや、`flyctl machines list --app bokrium` コマンドでもマシンの状態を確認できます。

### 期待されるコスト削減効果

- **削減率**: 約 30%（月額 1,200円 → 約 800円）
- **削減の仕組み**: 夜間7時間（全体の約29%）の CPU/RAM 課金が完全にゼロになります
- **課金が残る部分**: ルートファイルシステム（ストレージ）の維持費は継続します


### 注意事項

- GitHub Actions の cron は、混雑状況により数分〜最大30分程度遅延する場合があります
- 朝9時の `cron-job.org` によるメール配信は、マシンが既に8時に起動済みのため、遅延なく処理されます
- マシンの追加・削除があっても、`flyctl machines list` で自動的に最新のIDを取得するため、ワークフローの修正は不要です


### トラブルシューティング

| 問題                  | 原因               | 対処法                                     |
| :------------------ | :--------------- | :-------------------------------------- |
| Actions が実行されない     | cron の時刻設定ミス     | UTC 時刻で正しく指定されているか確認                    |
| `FLY_API_TOKEN` エラー | トークンの未登録・期限切れ    | `fly auth token` で再取得し、Secrets を更新      |
| マシンが起動しない           | 手動で停止したマシンが残っている | `flyctl machines list` で確認し、手動で `start` |


---- 

以上です。必要に応じてプロジェクト固有の情報（アプリ名、リージョンなど）を追記してください。


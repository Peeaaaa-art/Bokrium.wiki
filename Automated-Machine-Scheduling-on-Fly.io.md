## Fly.io マシンの夜間省コスト運用（GitHub Actions）

### 概要

日本時間の夜間（01:00〜08:00）は `min_machines_running` を `0` に切り替え、必要に応じて全マシン停止してコストを抑えます。  
朝（08:00）には `min_machines_running` を `1` に戻し、全マシンを起動して日中の応答性を確保します。

### 運用スケジュール

| 時間帯 | 動作 | 目的 |
| :-- | :-- | :-- |
| **毎日 JST 01:00** | `min_machines_running=0` を反映 + 全マシン停止 | 夜間の待機コスト削減 |
| **毎日 JST 08:00** | `min_machines_running=1` を反映 + 全マシン起動 | 日中の応答性確保 |

### 仕組み

対象ワークフロー: `/Users/hayashiakira/workspace/__Bokrium/Bokrium/.github/workflows/fly-sleep.yml`

- `cron` と `workflow_dispatch` の両方に対応
- `mode`（`night` / `day`）を解決し、値を厳密バリデーション（不正値は `exit 1`）
- `fly.toml` から一時ファイル `fly.schedule.toml` を生成し、`min_machines_running` を時間帯ごとに置換
- 現在イメージは決定的に取得
  - 第1候補: `flyctl releases --app bokrium --image --json` の最新リリース
  - フォールバック: `flyctl machines list --json` を更新時刻順でソートして最新機体のイメージ
- `flyctl deploy --config fly.schedule.toml --image ... --skip-release-command --update-only --strategy immediate` で、再ビルドを避けつつ設定反映
- 最後に夜は `stop`、朝は `start` を実行して即時反映

### ワークフロー例（要点）

```yaml
on:
  schedule:
    - cron: '0 16 * * *' # JST 01:00
    - cron: '0 23 * * *' # JST 08:00
  workflow_dispatch:
    inputs:
      mode:
        type: choice
        options: [night, day]
```

```yaml
- name: Resolve mode and min_machines_running
  run: |
    # mode 解決後に厳密チェック
    case "$MODE" in
      night) MIN_MACHINES=0 ;;
      day)   MIN_MACHINES=1 ;;
      *) echo "Invalid mode: '$MODE'. Expected 'night' or 'day'."; exit 1 ;;
    esac
```

### 必要な設定

1. GitHub Secrets  
- `FLY_API_TOKEN` を登録（`fly auth token` で取得）

2. `fly.toml` の基準設定  
対象: `/Users/hayashiakira/workspace/__Bokrium/Bokrium/fly.toml`

```toml
[http_service]
  auto_stop_machines = "suspend"
  auto_start_machines = true
  min_machines_running = 1
```

補足: `min_machines_running=1` は日中の基準値です。夜間はワークフローで `0` を反映します。

### 動作確認

1. GitHub Actions で `Fly Machines Schedule` を手動実行  
2. `mode=night` / `mode=day` を選択して実行  
3. ログで以下を確認  
- `min_machines_running = 0` または `1` の反映
- `Using image: ...`（イメージ解決）
- 夜: `machine stop`、朝: `machine start`

### 注意事項

- GitHub Actions の `cron` は数分程度の遅延が発生する場合があります。
- 夜間にアクセスがあればマシンは起動しますが、`min_machines_running=0` のためアイドル後は維持台数をゼロに戻せます。
- コスト削減率は夜間トラフィック量で変動します（完全無アクセス時に効果最大）。

### トラブルシューティング

| 問題 | 原因 | 対処 |
| :-- | :-- | :-- |
| ワークフロー失敗（Invalid mode） | `mode` が `day/night` 以外 | `workflow_dispatch` 入力を `day` か `night` に修正 |
| `FLY_API_TOKEN` エラー | Token 未設定・失効 | `fly auth token` を再発行して Secrets 更新 |
| イメージ解決失敗 | releases/machines 情報取得不可 | `flyctl releases --app bokrium --image --json` と `flyctl machines list --app bokrium --json` を確認 |
# Invitation

バラのモチーフ・予定の時間・メッセージのみで構成した、シンプルな静的招待ページです。

## 予定の切り替え

時刻（日本時間 `Asia/Tokyo` / `+09:00`）に応じて表示が切り替わります。

- **2026-12-26 15:00 まで**: `家を出る時間` / `13:00`
- **2026-12-26 15:00 以降**: `ディナー` / `17:30`

変更や追加は `index.html` 内の `SCHEDULE` 配列で行えます。

### 切り替え表示の確認

URL に `?at=2026-12-26T15:00` のようにクエリパラメータを付けると、指定時刻での表示を確認できます。

## デプロイ

### GitHub Pages

1. GitHub リポジトリの **Settings → Pages → Build and deployment → Source** を **GitHub Actions** に設定します。
2. `main` ブランチへ push すると `.github/workflows/deploy.yml` により自動で公開されます。

### Vercel

リポジトリを Vercel にインポートするだけで、ビルド設定不要でそのままデプロイできます（`vercel.json` 設定済み）。

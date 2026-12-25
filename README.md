# Invitation

バラのモチーフ・家を出る時間・メッセージのみで構成した、シンプルな静的招待ページです。

## 家を出る時間の変更

`index.html` の `<time class="departure-time">` を編集してください。

```html
<time class="departure-time" datetime="18:00">18:00</time>
```

## デプロイ

### GitHub Pages

1. GitHub リポジトリの **Settings → Pages → Build and deployment → Source** を **GitHub Actions** に設定します。
2. `main` ブランチへ push すると `.github/workflows/deploy.yml` により自動で公開されます。

### Vercel

リポジトリを Vercel にインポートするだけで、ビルド設定不要でそのままデプロイできます（`vercel.json` 設定済み）。

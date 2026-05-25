# app-pages

Apple App Store / App Store Connect 用の公開ページ置き場。

## 目的

- Privacy Policy（プライバシーポリシー）URL を公開
- Support URL（サポートページ）を公開
- Marketing URL（マーケティング情報）を公開

## 構成

- GitHub Pages で無料公開
- 公開URL: `https://snowkiss13.github.io/app-pages/`
- アプリごとにディレクトリを分離

## アプリ一覧

### ima-kore（いまコレ！）
シンプルなタスク補助アプリ。今やることを1つに絞るためのUIを提供。

- Privacy Policy: `https://snowkiss13.github.io/app-pages/ima-kore/privacy.html`
- Support: `https://snowkiss13.github.io/app-pages/ima-kore/support.html`
- Landing: `https://snowkiss13.github.io/app-pages/ima-kore/`

## 運用ガイド

- Privacy Policy は実装内容と同期させる（広告SDK、解析SDK、外部API追加時に更新必須）
- Apple審査に使うURLのため、軽率な表現や未確認記載は禁止
- 各ページは素のHTMLで作成（スマホ対応・viewport指定は含む）
- 既存ページは破壊しない

## GitHub Pages 有効化

リポジトリ設定で GitHub Pages を有効にする：

1. GitHub リポジトリページを開く
2. Settings > Pages
3. Source: Deploy from a branch
4. Branch: main, folder: / (root)
5. Save

設定後、数分で `https://snowkiss13.github.io/app-pages/` で公開開始。

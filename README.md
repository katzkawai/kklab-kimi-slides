# 名古屋観光ガイド スライド

名古屋の観光名所を紹介するプレゼンテーションです。[Reveal.js](https://revealjs.com/) 5.1.0（CDN読み込み）で作成しています。

## 構成

```
index.html   スライド本体（全14枚）
images/      写真素材（Wikimedia Commons のフリーライセンス画像）
```

## ローカルでのプレビュー

```bash
python3 -m http.server 8000
# ブラウザで http://localhost:8000 を開く
```

## GitHub Pages での公開手順

1. GitHub 上にリポジトリを作成する（例: `kklab-kimi-slides`）
2. このディレクトリを push する

   ```bash
   git init
   git add index.html images/ README.md
   git commit -m "Add Nagoya sightseeing slides"
   git branch -M main
   git remote add origin git@github.com:<ユーザー名>/<リポジトリ名>.git
   git push -u origin main
   ```

3. GitHub のリポジトリ画面で **Settings → Pages** を開く
4. **Source** を `Deploy from a branch` にし、Branch に `main` / `/ (root)` を選択して Save
5. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開される

## レイアウトについて

- スライドサイズは 1280×720 基準。各スライドのコンテンツ量（箇条書きの行数・画像の高さ固定）をこの高さに収まるよう調整済み
- コンテンツを追加する場合は、1スライドあたり箇条書き4〜5項目までを目安にすると上下のはみ出しを防げます

## 写真のライセンス

すべての写真は Wikimedia Commons のフリーライセンス画像（CC BY / CC BY-SA）を使用しています。
作者・ライセンスの一覧はスライド最終枚「写真クレジット」を参照してください。

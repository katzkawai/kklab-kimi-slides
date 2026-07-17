# 名古屋観光ガイド スライド

名古屋の観光名所を紹介するプレゼンテーションです。[Reveal.js](https://revealjs.com/) 5.1.0（CDN読み込み）で作成しています。

このリポジトリのスライドは **Kimi K3**（Kimi Code CLI）によって作成されました。

公開中: https://katzkawai.org/kklab-kimi-slides/

## リポジトリの内容

```
index.html   スライド本体（全14枚）
images/      写真素材9点（Wikimedia Commons のフリーライセンス画像）
README.md    このファイル
```

スライドの構成:

- タイトル（名古屋城の背景写真）
- 名古屋の概要
- 観光スポット紹介 … 名古屋城 / 熱田神宮 / 大須観音・大須商店街 / 名古屋市科学館 / リニア・鉄道館 / 名古屋港水族館 / 徳川園 / 中部電力 MIRAI TOWER
- 名古屋めし（ひつまぶし・味噌カツ・手羽先・モーニングなど）
- 名古屋へのアクセス、モデルプラン
- 写真クレジット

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

## 自動進行について

- 10秒ごとに自動で次のスライドに進み、最後まで行くと最初にループします
- 矢印キーやクリックで手動操作すると自動進行は停止します
- 間隔の変更・無効化は `index.html` 末尾の `Reveal.initialize` 内の `autoSlide`（ミリ秒）を編集してください。`autoSlide: 0` で無効になります

## 写真のライセンス

すべての写真は Wikimedia Commons のフリーライセンス画像（CC BY / CC BY-SA）を使用しています。
作者・ライセンスの一覧はスライド最終枚「写真クレジット」を参照してください。

## 更新履歴

- **2026-07-17** — 自動進行機能を追加（10秒間隔・ループ再生・手動操作で自動停止）
- **2026-07-17** — 初版公開（全14枚）。GitHub Pages で公開開始

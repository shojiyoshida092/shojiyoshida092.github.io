# yoshida-ultrafast-spm.net

吉田昭二（筑波大学）個人研究サイトのソース一式。
Hugo + Hugo Blox で構築し、`main` ブランチへ push すると GitHub Actions が自動でビルドして公開します。

- 公開URL: https://yoshida-ultrafast-spm.net/
- 日本語ページ: https://yoshida-ultrafast-spm.net/ja/

---

## 1. 初回セットアップ

### 1-1. リポジトリを作って push する

GitHub で `shojiyoshida092.github.io` という名前の **public** リポジトリを作成し、このフォルダの中身を push します。

```bash
cd <このフォルダ>
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/shojiyoshida092/shojiyoshida092.github.io.git
git push -u origin main
```

### 1-2. GitHub Pages を Actions ビルドに切り替える

リポジトリの **Settings → Pages** で、`Source` を **GitHub Actions** に変更します。
（`Deploy from a branch` のままだとビルドされません）

### 1-3. カスタムドメインを登録する（DNSより先に）

同じ **Settings → Pages** の `Custom domain` に

```
yoshida-ultrafast-spm.net
```

を入力して Save。**DNSレコードの設定より先に、必ずこちらを済ませてください。**

### 1-4. DNSレコードを設定する

ドメインのDNS管理画面（Cloudflare等）で以下を登録します。

| 種類 | 名前 | 値 |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | shojiyoshida092.github.io |

Cloudflare を使う場合は、各レコードの**プロキシをオフ（グレーの雲）**にしてください。
オレンジのままだと GitHub が証明書を発行できません。

反映には最大24時間かかることがあります。

### 1-5. HTTPS を有効にする

DNS が反映されたら **Settings → Pages** で `Enforce HTTPS` にチェック。

---

## 2. 日常の更新

ファイルを編集して push するだけです。1〜2分でサイトに反映されます。

```bash
git add -A
git commit -m "Update research page"
git push
```

GitHub のウェブ画面上で直接ファイルを編集してコミットしてもビルドが走ります。
軽微な修正はそちらが手軽です。

### どのファイルを編集するか

| 内容 | ファイル |
|---|---|
| トップページ（英語） | `content/en/_index.md` |
| トップページ（日本語） | `content/ja/_index.md` |
| 研究内容 | `content/en/research.md` / `content/ja/research.md` |
| 装置一覧 | `content/en/instrumentation.md` |
| 研究費 | `content/en/funding.md` / `content/ja/funding.md` |
| 講義 | `content/en/teaching.md` |
| プロフィール（所属・肩書・リンク） | `data/authors/me.yaml` / `me-ja.yaml` |
| ナビゲーションメニュー | `config/_default/menus.yaml` / `menus.ja.yaml` |
| ヘッダー画像 | `static/img-header.jpg` |
| ヘッダーのタイトル文字・配置 | `layouts/_partials/site-hero.html` |

### 論文を追加する

`content/en/publications/<英小文字とハイフンのスラッグ>/index.md` を新規作成します。
自分自身は著者リストの中で `me` と書くと、プロフィールへのリンクになります。

```yaml
---
title: "論文タイトル"
authors:
  - "First Author"
  - me
  - "Hidemi Shigekawa"
date: "2026-04-01T00:00:00Z"
publishDate: "2026-04-01T00:00:00Z"
publication_types: ["article-journal"]
publication:
  name: "Physical Review Letters"
  volume: 136
  issue: 14
  pages: "146801"
peer_reviewed: true
links:
  - name: DOI
    url: "https://doi.org/..."
---
```

`publication_types` に使える値:

- `article-journal` … 学術論文
- `paper-conference` … 国際会議プロシーディングス
- `book` … 著書・分担執筆
- `thesis` … 学位論文

トップページの「Featured」欄に出したい論文には `featured: true` を追加します。

BibTeX から一括登録したい場合は、`publications.bib` をリポジトリ直下に置いて push すると、
`import-publications` ワークフローが Markdown に変換した Pull Request を作ってくれます。

---

## 3. ローカルで確認する（任意）

push 前に手元で確認したい場合のみ。Node.js が必要です。

```bash
npm install -g pnpm
pnpm install
pnpm dev
```

`http://localhost:1313/` で確認できます。Hugo は extended 版 v0.170.1 以上が必要です。

---

## 4. このサイト固有のカスタマイズ

テンプレート（Hugo Blox `academic-cv`）に対して、以下を独自に追加しています。
Hugo Blox を更新する際は、これらが上書きされていないか確認してください。

- `layouts/baseof.html` … 全ページ共通でヘッダーを差し込むための上書き
- `layouts/_partials/site-hero.html` … 画面幅いっぱいのヘッダー画像とタイトル文字
- `layouts/_partials/ja-typography.html` … 日本語ページのみ Noto Serif JP を適用
- `config/_default/menus.ja.yaml` … 日本語版のナビゲーション
- `config/_default/languages.yaml` … `content/en` と `content/ja` の言語分離
- `static/CNAME` … カスタムドメイン

ヘッダー画像は実測データ（WTe₂ のSTM像とTHz波形）から生成したものです。

---

## 5. 注意点

- **`static/CNAME` を消さないでください。** 消すとカスタムドメインの設定が外れることがあります。
- **ドメインの自動更新をオンのままにしてください。** 失効するとURLが使えなくなります。
- `Upgrade HugoBlox` ワークフローは手動実行のみに設定してあります（Actions タブから実行）。
  上記のカスタマイズと競合する可能性があるため、実行後は必ずプレビューを確認してください。
- ビルドが失敗した場合は Actions タブに赤いマークが出ます。ログに原因が表示されます。
  公開中のサイトは失敗しても前のまま残るので、表示が壊れることはありません。

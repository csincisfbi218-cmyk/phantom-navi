# PHANTOM NAVI

「eソードアート・オンライン ファントム・バレット」専用の実戦記録・設定推測アプリ。サラリーマンパチ太郎の連携アプリです。

- 1ファイル（`index.html`）で動くブラウザアプリ。ビルド不要
- 記録は利用者のブラウザ内（localStorage、キー `pbnavi.v1`）に保存。サーバーには何も送りません
- 外部から読み込むのは Google Fonts と jsDelivr のフォントだけ（読み込めなくても動作します）

> **このリポジトリは非公開（Private）にしてください。** 有料記事の特典アプリなので、公開リポジトリにすると誰でも無料で手に入ってしまいます。Netlify は非公開リポジトリからでも公開できます。

## ファイル構成

```
phantom-navi/
├─ index.html              アプリ本体（これだけで動きます）
├─ manifest.webmanifest    ホーム画面に追加したときの名前・アイコン・色
├─ icons/
│  ├─ favicon.svg          ブラウザのタブのアイコン
│  ├─ apple-touch-icon.png iPhone のホーム画面用（180px）
│  ├─ icon-192.png         Android 用
│  ├─ icon-512.png         Android 用
│  └─ icon-maskable-512.png Android の丸・角丸アイコン用
├─ netlify.toml            Netlify の設定（キャッシュ・検索除け）
├─ robots.txt              検索エンジンに載せない
├─ CHANGELOG.md            更新履歴
└─ README.md               このファイル
```

## 公開手順（Netlify）

1. GitHub に非公開リポジトリを作り、このフォルダの中身をそのまま入れる
2. Netlify で「Add new site」→「Import an existing project」→ そのリポジトリを選ぶ
3. ビルド設定は空のままでOK（`netlify.toml` で公開フォルダを指定済み）
4. 公開されたURLをスマホで開き、次を確認する
   - 下のタブが「Powered by Netlify」バッジに隠れていない
   - 「ホーム画面に追加」で PHANTOM NAVI のアイコンと名前になる
5. URL を note 記事の有料部分に貼る

## 更新手順

1. Claude で作っているアーティファクト版の `index.html` を最新にする
2. このリポジトリの `index.html` を差し替える。**ただし `<head>` の中の次の行は残す**（アーティファクト版には入っていません）

   ```html
   <meta name="theme-color" content="#07090c">
   <meta name="apple-mobile-web-app-capable" content="yes">
   <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
   <meta name="apple-mobile-web-app-title" content="PHANTOM NAVI">
   <link rel="manifest" href="/manifest.webmanifest">
   <link rel="icon" href="/icons/favicon.svg" type="image/svg+xml">
   <link rel="apple-touch-icon" href="/icons/apple-touch-icon.png">
   ```

   `<meta name="viewport" …>` の行のすぐ下に入っています。
3. `CHANGELOG.md` に変更点を書く
4. コミットしてプッシュすると、Netlify が自動で公開し直す
5. 公開版を一度スマホで開いて、表示と動作を確認する（試しに入れた記録は「リセット」で消す）

利用者の記録はブラウザに残るので、アップデートしても消えません。保存データの形（`pbnavi.v1` の中身）を変えるときは、古いデータも読めるように変換を入れてください。

## 注意

- アーティファクト版と公開版は別のサイト扱いなので、記録は共有されません
- 自分で公開版を開くと、Netlify のアクセス数に自分の分も入ります
- 示唆・スペックは導入前の公開情報、期待値は導入前の試算です

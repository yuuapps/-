# ショットノート（ゴルフのショット記録アプリ）

iPhone の Safari で使う、ゴルフのショット記録 Web アプリです。GitHub Pages（main ブランチのルート）で公開しています。
公開 URL: https://yuuapps.github.io/-/

利用者とのやり取りは日本語で行う。画面の文言も日本語。主な利用環境は iPhone の Safari（ホーム画面に追加して起動）。

## ファイル構成

| ファイル | 中身 |
|---|---|
| `index.html` | アプリ本体。CSS と、Leaflet などのライブラリと、アプリのソースがすべて入っている |
| `sw.js` | Service Worker。圏外でも起動するためのキャッシュ |
| `assets-1.json` / `assets-2.json` | 旧版を開いたままの端末のためだけに残す互換用データ。**編集・削除しない**。v30 は直接読み込まず、端末内の旧キャッシュから一度だけ3パックへ移行する |
| `base.json` | 全版共通の一覧・アイコンなど。起動時に常に読み込む（`?v=1`） |
| `assets-kaho.json` など `assets-<コース>.json` | 朝陽・ミッションバレー・トム・ワトソンを含む全9コースの写真と図。コースごとに別ファイルなので、追加時は利用者がそのファイルだけをダウンロードする |
| `course-info.json` | 全9コースの名前・PAR・距離・回る順番。元の3コースは住所・県・市町村・中心座標・ホール数も持つ。起動時に常に読み込む（写真・図は含めない） |
| `tools/` | コース追加用の PowerShell スクリプトと、各コースのティー・グリーン位置の元データ（`tools/courses/*-holes.json`）。アプリからは読み込まない |

アプリのソースは `index.html` の中の `<script type="text/plain" id="source-○○.js">` ブロックにある。

- `source-model.js`: データ構造、距離計算、集計（`stats`）、バックアップの検証（`validateState`）
- `source-regional.js`: ゴルフ場検索、航空写真タイルの URL
- `source-gps-tracker.js`: GPS
- `source-course-transform.js`: コース図と航空写真の位置合わせ
- `source-app.js`: 画面と操作のすべて

ページ末尾のローダーがこれらを ES モジュールとして読み込む。`from './model.js?v=15'` のような import 文の `?v=数字` は、ローダーが置き換えるので変更不要。

## 更新するときのルール（必ず守る）

1. **`sw.js` の `const CACHE='shot-note-N'` の N を 1 つ上げる。** 上げないと、iPhone は古い `index.html` を表示し続ける。
2. `index.html` の「設定」画面にある `SHOT NOTE v1.xx` の表記も 1 つ上げる。
3. 元の3コースも通常のパックとして保存・読込・削除する（本人承認済み）。`assets-choyo.json`・`assets-mission.json`・`assets-tom.json` は `?v=1`。`assets-1.json` / `assets-2.json` と旧URLの `?v=16` は旧版互換のため残し、変更・削除しない。新しい版の常時保存は `base.json?v=1` と `course-info.json?v=2`。移行は全パックの読込確認後に限り端末の旧エントリーを消し、失敗時は旧データを保持する。
4. ショットのデータに新しい項目や値を足すときは、`validateState`（`source-model.js`）がそれを受け入れるように直す。古いバージョンで作ったバックアップも読み込めるようにする（後方互換）。
5. **スコアやパット数の記録機能は追加しない。** 利用者は別の楽天のアプリで記録している。
6. 記録は端末内（IndexedDB）だけに保存する。記録を外部に送信する処理は追加しない。
7. 変更は小さく 1 つずつ。**確認が済んだら main に直接 push して反映まで済ませてよい**（利用者の希望）。push 後、公開 URL の `sw.js` が新しい `CACHE` 名になったことを確かめてから報告する。
   - main への push が拒否されたときだけ、ブランチからプルリクエストを作り、「GitHub アプリで Merge してください」と伝える。
   - 報告では、何が変わったかを日本語で短く書き、「ホーム画面のアプリを完全に閉じて開くのを 2 回」と更新方法を添える。

## 保存できるコースを追加するとき

1. コース図（公式サイトのホール別画像が望ましい）と PAR・距離・HDCP を集め、航空写真でホールごとのティーとグリーンの位置を読み取って `tools/courses/<key>-holes.json` を作る（形式は `kaho-holes.json` を参照。`dTee`/`dGreen` はコース図画像上の座標）。
2. `tools/build-course.ps1` で `assets-<key>.json` を作る（国土地理院の写真タイルを取得して埋め込む）。
3. `index.html` の `COURSE_OPTIONS` と、`['choyo-cc',...]` の3か所（`DETAIL_IDS` と `validateState`）にコース ID（カタログの `gora-…` をそのまま使う）を追加し、`COURSE_OPTIONS` に `pack: './assets-<key>.json?v=1'` と概算容量の `mb` を足す。ビルド時に `course-info.json` の該当 ID も更新される。他コースの住所・座標などの追加項目は必ず保持する。ローダーや `sw.js` の `FILES` には追加しない。パックの内容を変えたら `pack` の `?v=` を上げ、基本情報を変えたら `course-info.json` の `?v=` も上げる。
4. 27ホールのコースは `holes.json` を1〜27番の通し番号で作り、`build-course.ps1` に `-Segments 'ブルー,グリーン,ホワイト'`（コース一覧の名前と同じ表記・順番）を渡す。`validateState` の `layoutIndex` の上限（26 を許すコース ID）にも足す。
5. 位置は目安。利用者は前日に「ホールの枠を調整する」で直せる。

## 確認方法

- ローカルで確認するときは、リポジトリのルートで簡単な HTTP サーバーを起動し（例: `python3 -m http.server 8000`）、`http://localhost:8000/` を開く。`file://` で開くと JSON の読み込みや Service Worker が動かない。
- 画面幅 375px 前後（iPhone）で表示が崩れないこと、ブラウザーのコンソールにエラーが出ないことを確認する。
- 記録 → 再読み込み → 記録が残っている、の流れを確認する。

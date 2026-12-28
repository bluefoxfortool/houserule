# TRPG ハウスルール帳

DB不要・フロントエンド完結（`trpg_house_rules.json` 読込 + `localStorage` 保存）で動作するシンプルなハウスルール閲覧・編集サイトです。

## 同梱ファイル
- `index.html`: 本体
- `trpg_house_rules.json`: ルールデータ本体（起動時にここから取得）

## 注意点（重要）
`fetch('./trpg_house_rules.json')` で読み込むため、**`file://` で直接開くとブラウザの制限でJSON取得に失敗することがあります**。
ローカルで動かす場合は簡易HTTPサーバー経由で開いてください（例: `python -m http.server`）。

## 使い方
1. `index.html` と `trpg_house_rules.json` を同じフォルダに置いたままHTTPサーバーで開く。
2. 「閲覧」タブで対象メンバーをプルダウンから選ぶ。
3. 「編集」タブで書き換えると `localStorage` に自動保存される。
4. 「この人のJSONをコピー」で選択中メンバーのJSONをコピーできる。
5. 「JSON保存」「JSON読込」「JSONから再読込」でファイル入出力・リセットが可能。

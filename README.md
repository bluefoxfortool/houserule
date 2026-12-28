# TRPG ハウスルール帳 & リンク集

DB不要・フロントエンド完結（`trpg_house_rules.json` 読込 + `localStorage` 保存）で動作する、ハウスルール閲覧・編集サイトとリンク集です。

## 同梱ファイル
- `index.html`: ハウスルール帳（シンプルUI、`trpg_house_rules.json` 読込 + `localStorage` 保存）
- `trpg_house_rules.json`: ハウスルールデータ本体（しと / すみ / あきの）
- `links.html`: 卓のリンク集（ポップ＆かわいいUI、HTML直接編集のハードコード）

## 注意点（重要）
`fetch('./trpg_house_rules.json')` で読み込むため、**`file://` で直接開くとブラウザの制限でJSON取得に失敗することがあります**。
ローカルで動かす場合は `python -m http.server` などの簡易HTTPサーバー経由で開いてください。

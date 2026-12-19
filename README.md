# DISASTER PREP JAPAN｜実践防災・あんしんラボ 事業サイト

公開 URL：https://d-prep.com/（GitHub Pages・`main` の `/ (root)`。独自ドメインは `CNAME`）

- `index.html`：事業サイト本体（CSS・JS はインライン）
  - `GOOGLE_FORM_URL`：お問い合わせの Google フォーム。空のあいだは「準備中」と表示
  - `GA_ID`：Google アナリティクス（GA4）の測定 ID。空なら読み込まない
- `assets/`：マーク（3D の画像）・アイコン・リンク共有用の画像・`photos/`（ページの写真。すべて自社教材の画面で、外部の写真素材は使わない）
- 教材（3D防災学習教材）は別のリポジトリ（`dpj-lab/kiken-game`）で、https://dpj-lab.github.io/kiken-game/ に公開しています。
  マークの画像は kiken-game の `tools/make-marks.mjs` で作ったものです。

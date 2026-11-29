# 11 fan

<p align="center">
  <img src="assets/11fan-logo-wide.png" alt="11 fan" width="320">
</p>

**0.11.0**

11 fan（イレブンファン）は、自分だけのイレブンを組めるアプリです。  
フォーメーションの上で、選手のポジション・背番号・名前を変えたり、自由に配置できます。

11 fan (Eleven Fan) is an app for building your own eleven.  
On the formation, you can change each player’s position, number, and name, and place them freely.

このリポジトリには、アプリ本体 `11fan.html`、ロゴ（`assets/`）、`LICENSE`、この README が入っています。  
This repository contains the app (`11fan.html`), logo files (`assets/`), `LICENSE`, and this README.

---

## 日本語

### できること

- ひな形（4-4-2、4-3-3 など）を選んで、すぐに並べ始められる
- ポジションごとに色分けした駒に、名前と背番号（0〜99）を付けられる
- ドラッグで自由に配置。「元に戻す」でやり直せる
- マイチームに複数保存。複製・削除・JSONの書き出しと読み込みもできる
- 完成したら画像で保存して、友だちと見せ合える
- 表示を日本語 / 英語で切り替えられる

### 使い方

1. `11fan.html` を、パソコンのブラウザで開く（ファイルをダブルクリックしても構いません）。ダウンロード版はパソコン向けです。ダウンロードしたファイルは、オフラインでも使えます。
2. 「新規作成」を押し、ひな形のフォーメーションを選びます。ピッチに 11 人が配置されます。
3. 「編集」に切り替えると、駒をドラッグして動かせます。「閲覧」では画面をスクロールでき、駒は固定です。
4. チーム名や選手名を入力します。内容は、このブラウザの中だけに保存されます。
5. 「マイチーム」から、保存したチームを開いたり、複製・削除できます。
6. 必要なら「JSON書き出し」「JSON読み込み」「画像として保存」を使います。

サイト版（紹介ページからブラウザで開く版）もあります。パソコンでもスマホでも使えます。

### データの保存

- チームは、Cookie（クッキー）ではなく、お使いのブラウザのローカルストレージに保存します。サーバーには送りません。
- 同じパソコンでも、サイト版とダウンロード版では保存場所が別です。一方で作ったチームは、もう一方には出ません。別のブラウザや別の端末でも共有されません。
- 「JSON書き出し」は、いま開いているチームの控えを 1 ファイルに取ります。「JSON読み込み」は上書きせず、新しいチームとして追加します。保存できるのは 50 チームまでです。
- ブラウザのデータを消すと、保存したチームも消えます。大切なチームは JSON 書き出しで控えてください。

### 動作環境

- 現行のパソコン用ブラウザ（Chrome、Edge、Firefox、Safari などの最近の版）
- サーバーの用意や、追加のインストールは不要です
- 1 つの HTML ファイルだけで動作します（外部ライブラリや画像の読み込みはありません）

### ライセンス

MIT ライセンスです。詳細は `LICENSE` を参照してください。

名前「11 fan」とロゴは、MIT ライセンスの対象外です。コードは自由に利用できますが、「11 fan」の名前とロゴを、別のアプリやサービスの名前・ロゴとして使うことはご遠慮ください。

### 補足

アプリの表示名は、単一 HTML ファイル先頭の `APP.name` で管理しています。ロゴは同じ場所の `APP.logo` です。ファイル名は `11fan.html` です。保存用の内部ID（`my11` など）は、既存データのために変えていません。

配布時点の `11fan.html` には、検索エンジン向けの `robots`（noindex）の meta タグが入っています。公開サイトに載せて検索対象にしたい場合は、そのタグを外すかどうかを利用者が判断してください。

---

## English

### What you can do

- Pick a formation template (4-4-2, 4-3-3, and others) and start lining players up right away
- Color-coded tokens by position, with a name and a shirt number (0–99)
- Drag to place them freely. Use “Undo” to try again
- Save multiple teams in My Teams. Duplicate, delete, and export or import JSON
- When you are done, save an image and share it with friends
- Switch the interface between Japanese and English

### How to use

1. Open `11fan.html` in a computer browser (double-clicking the file is fine). The download version is for computers. After you download it, you can also use it offline.
2. Choose **New team** and pick a formation template. Eleven players appear on the pitch.
3. Switch to **Edit** to drag players. In **View**, you can scroll and the players stay in place.
4. Enter a team name and player names. Changes are saved in this browser only.
5. Use **My teams** to open, duplicate, or delete a saved team.
6. Optionally export or import JSON, or save a PNG image.

There is also a site version, opened from the intro page in a browser. It works on a phone or a computer.

### Where data is stored

- Teams are saved in your browser’s local storage, not in cookies. Nothing is sent to a server.
- The site version and the download version keep data in different places, even on the same computer. A team you make in one will not appear in the other. Data is also not shared across browsers or devices.
- **Export** saves the team you currently have open (one team per file). **Import** adds it as a new team; it does not overwrite. You can save up to 50 teams.
- Clearing the browser’s site data will delete saved teams. Export JSON if you want a backup.

### Requirements

- A current computer browser (recent Chrome, Edge, Firefox, Safari, or similar)
- No server and no extra software
- A single HTML file (no external libraries or image files)

### License

MIT License. See `LICENSE`.

The name “11 fan” and the logo are not covered by the MIT License. You are free to use the code, but please do not use the name “11 fan” or its logo as the name or logo of another app or service.

Copyright © 2026 moro7584

### Notes

The display name is defined as `APP.name` at the top of the single HTML file. The logo lives in `APP.logo` in the same place. The filename is `11fan.html`. Internal storage IDs (such as `my11`) were left unchanged so existing saved data keeps working.

The HTML file currently includes a `robots` meta tag with `noindex`. If you publish it on a public site and want search engines to index it, you can decide whether to remove that tag.

---

Grok Botの助けを借りて作りました（Built with the help of Grok Bot）

紹介ページ: https://jlfan.jp/11fan/

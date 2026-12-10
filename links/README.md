# links/

`https://yusei193.github.io/imoutoid-audio/links/` → Googleサイト「Links」ページに「ページ全体の埋め込み」で配置。

## ファイル
- `index.html` … リンクページ本体（ダーク/サイバー配色・BBSと同一デザインシステム）
- `links.json` … 管理用データ（サイト情報・相互リンク・関連リンク）。ページはここから描画する
- `banner.png` … 200×40 表示用バナー（実寸 600×120px・透過PNG）
- `banner88.png` … 88×31 表示用ミニバナー（実寸 264×93px・透過PNG）

## データ構造（links.json / GAS 共通）

```json
{
  "updated_at": "2026-12-07T16:10:27+09:00",
  "site": {
    "name": "imoutoid informal archive",
    "url": "https://www.imoutoid.net/",
    "bannerUrl": "https://…/links/banner.png",
    "miniBannerUrl": "https://…/links/banner88.png",
    "description": "故人ミュージシャン imoutoid の音源・記録を集めた非公式アーカイブ",
    "contactUrl": "https://www.imoutoid.net/contact",
    "xUrl": "https://x.com/imoutoid_arc"
  },
  "mutualLinks": [
    {
      "name": "サイト名",
      "url": "https://example.com/",
      "bannerUrl": "https://example.com/banner.png",
      "description": "一言紹介",
      "tag": "BLOG"
    }
  ],
  "relatedLinks": [
    { "name": "サイト名", "url": "https://example.com/", "description": "紹介", "tag": "SITE", "bannerUrl": "" }
  ]
}
```

- `site.name` / `site.url` / `site.bannerUrl` / `site.description`
  → LINK TO US のサイト名・URL・バナー・紹介文と、コピペ用HTMLタグ（URL／バナー付き／テキスト）を自動生成する。
- `site.bannerUrl` を変えるだけでバナーが差し替わる（サイズは読み込み時に実測し、表示幅200pxに合わせた `width` / `height` をタグに入れる）。
- `site.miniBannerUrl` は任意。空ならミニバナー欄ごと非表示。
- `site.contactUrl` / `site.xUrl` は「相互リンク募集中」カードのボタンに使う（任意・省略可）。
- `mutualLinks` … 相互リンク。1件足すだけでカードが増える。`bannerUrl` があればカードにバナーを表示。
- `relatedLinks` … 関連サイト・資料。`tag` はカード左上のラベル、`host` 省略時はURLから自動。
- `updated_at` … ステータスバーの LAST UPDATE に表示。

### バナー画像の置き場所
`bannerUrl` は絶対URLで指定する（コピペ用タグにそのまま入るため）。
自分たちで画像を置く場合は `links/banner.png` を同じファイル名で差し替えれば、URLは変わらない。

## データの取得元（GAS 接続）

`links/index.html` の先頭付近:

```js
var GAS_ENDPOINT = ''; // 例: 'https://script.google.com/macros/s/AKfy…/exec'
```

- **空のとき** … `./links.json` を読む（現在の状態）。
- **設定したとき** … `?mode=get&_=<timestamp>` をGETし、返った JSON を表示する。失敗時は `links.json` にフォールバックし、それも失敗したら `index.html` 内の `DATA_DEFAULT` で表示（ステータスが `DEFAULT DATA` になる）。

### GAS 側のAPI契約（管理ミニアプリ用）

GET `{GAS_ENDPOINT}?mode=get`
```json
{ "ok": true, "data": { "updated_at": "...", "site": {...}, "mutualLinks": [...], "relatedLinks": [...] } }
```
（`data` で包まず、上のオブジェクトをそのまま返しても動く）

GET を CORS で読めない環境のために、`callback=` パラメータ付きのJSONP要求もフォールバックで投げる（実装する場合は `callback(JSON)` を返す。不要なら無視されて `links.json` に落ちる）。

POST `{GAS_ENDPOINT}`（`Content-Type: text/plain` のJSON本文。Apps Script の doPost はこれで受ける）
```json
{ "action": "saveSite", "site": { "name": "...", "url": "...", "bannerUrl": "...", "description": "..." } }
{ "action": "addMutual", "item": { "name": "...", "url": "...", "bannerUrl": "", "description": "", "tag": "" } }
{ "action": "updateMutual", "index": 0, "item": { ... } }
{ "action": "deleteMutual", "index": 0 }
```
または一括で:
```json
{ "action": "save", "site": {...}, "mutualLinks": [...], "relatedLinks": [...] }
```
応答は `{ "ok": true, "updated_at": "..." }` を返す。反映後、ページを再読み込みすると最新が出る。

## 公開の相互リンク申請（`submitMutual`）— フォームから即時反映

`index.html` の「現在、相互リンク募集中です」カード内「＋ 相互リンクを申請する（即時反映）」から開くフォームが、
管理キーなしで下のアクションをPOSTする。送信後はその場でデータを読み直し、`MUTUAL LINKS` 一覧に新しいカードを出す。

```json
{ "action": "submitMutual", "item": { "name": "...", "url": "https://...", "bannerUrl": "", "description": "", "tag": "SITE" }, "hp": "" }
```

- `hp` はハニーポット。空でないと `{"ok":false,"error":"rejected"}`。
- 検証: `name` 1〜60文字 / `url` `^https?://` かつ250文字以内 / `bannerUrl` 空または `^https?://` かつ300文字以内 /
  `description` 120文字以内 / `tag` は `SITE` `BLOG` `MUSIC` `LABEL` `ARCHIVE` `OTHER`（不正値・空は `SITE`）。
- `bannerUrl` には画像ファイルを選んだ場合の data URI も入れられる（`^data:image/(png|jpeg|gif|webp);base64,[A-Za-z0-9+/=]+$`、100,000文字以内）。
  XSS 防止のため `image/svg+xml` などの data URI は `invalid_banner` で弾く。
- フォームの「📷 画像ファイルを選ぶ」は、`canvas` で幅400pxまで・16,000文字以内に自動で軽量化してから `data:` URI として送る
  （スクリプトプロパティの残り容量が少ないため小さめ。重すぎて入らないときは縮小を繰り返し、無理ならエラー表示）。
- `PropertiesService` の保存上限（500KB）に達したときは `{"ok":false,"error":"storage_full"}`。その場合フォームは管理者への連絡を案内する。
- 既存 `mutualLinks` とURLが一致（末尾スラッシュ・大文字小文字を無視）すると `{"ok":false,"error":"already_registered"}`。
- 成功時は `{"ok":true,"updated_at":"...","item":{...},"count":12}` を返し、`LockService` で排他して末尾に追加する。
- 管理者用アクション（`save` / `saveSite` / `addMutual` / `updateMutual` / `deleteMutual`）は従来どおり `key` 必須。
- 募集投稿用の直リンク: `https://yusei193.github.io/imoutoid-audio/links/#apply`（開くとフォームが展開・スクロール）。

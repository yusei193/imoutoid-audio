# links/

`https://yusei193.github.io/imoutoid-audio/links/` → Googleサイト「Links」ページに埋め込み。

## ファイル
- `index.html` … リンクページ本体（ダーク/サイバー配色・BBSと同一デザインシステム）
- `links.json` … 相互リンク一覧。ここに1件足すだけでカードが並ぶ
- `banner.png` … 200×40 表示用バナー（実寸 600×120px・透過PNG）
- `banner88.png` … 88×31 表示用ミニバナー（実寸 264×93px・透過PNG）

## 相互リンクを追加する
`links.json` の `items` 配列に1件追加してコミットするだけ。

```json
{
  "updated_at": "2026-12-07T15:53:27+09:00",
  "site": { "name": "imoutoid informal archive", "url": "https://www.imoutoid.net/" },
  "items": [
    {
      "name": "サイト名",
      "url": "https://example.com/",
      "description": "一言紹介（任意）",
      "tag": "BLOG",
      "banner": "./banners/example.png"
    }
  ]
}
```

- `name` … カードの見出し（省略時はホスト名）
- `url` … 必須。`http(s)://` 以外は無視される
- `description` … 任意の紹介文
- `tag` … カード左上のラベル（省略時 `SITE`）
- `host` … 表示用ホスト名（省略時はURLから自動）
- `banner` … 相手サイトのバナー画像パス（200×40 想定・任意）
- `updated_at` … 更新日。ステータスバーの LAST UPDATE に表示

## バナーを差し替える
正式版ができたら `banner.png`（600×120px）と `banner88.png`（264×93px）を同じファイル名で置き換えるだけ。
HTMLタグのURLは変わらないので、既にリンクしてくれているサイトにもそのまま反映される。

# 竹銛世海 ホームページ

竹銛を広めるためのサイト。いまは関係者向けのプレビュー版
（`index.html` の `noindex` で検索エンジンには載せていない）。

## ファイル

| ファイル | 中身 |
|---|---|
| `index.html` | ページのすべて（文章・見た目・動き） |
| `img/` | 写真6枚 |

## よく変えるところ（`index.html` の下のほう、`<script>` の中）

- `SNS` … Facebookグループ・Instagram・YouTubeの宛先と、一覧に出す動画
- `STORIES` … 「海の話」。1話＝1つの `{ title, gist, body }`
- `ATELIER` … アトリエの写真の帯（写真と説明）

直すときは、Claude に「海の話を1つ足して」「動画を差し替えて」のように頼む。

## 正式に公開するとき

`index.html` の `<meta name="robots" content="noindex, nofollow">` の1行を消す。
フッターの「デモ版です。…」の一文も、本番の文面に差し替える。

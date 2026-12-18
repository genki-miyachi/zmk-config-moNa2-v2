# レイヤー設計ルール

## レイヤー構成 (固定)

| Layer | #define | 内容 | 発動方法 |
|-------|---------|------|---------|
| 0 | HOME_MAC | ホーム (Mac) | `&bt_home_N` |
| 1 | HOME_IPHONE | ホーム (iPhone + Jump Desktop)。Mac と違うキーだけ書く | `&bt_home_N` |
| 2 | NUM | 数字 + 矢印 | `&lt NUM SPACE` |
| 3 | SYM | 記号 | `&lt SYM ENTER` |
| 4 | MEDIA | メディア / Rectangle | `&mo MEDIA` / `&lt MEDIA SPACE` |
| 5 | MEDIA_IPHONE | MEDIA のうち iPhone で違うキーだけ | conditional layer (HOME_IPHONE + MEDIA) |
| 6 | BT_TAB | ブラウザタブ + BT管理 | `&lt BT_TAB SEMICOLON` |
| 7 | MOUSE | マウスボタン | オートマウス自動発動 (`zip_temp_layer 7 500`) |
| 8 | SCROLL | スクロール | MOUSEレイヤーのK位置 `&mo SCROLL` |

## ルール

- 大きい番号ほど優先されるので、ホームレイヤーは必ず先頭、MOUSE と SCROLL は必ず末尾に置く
- keymap内では数字リテラルではなく `#define` 名を使う
- 番号が変わったら keymap の `#define`、`mona2.dtsi` の `zip_temp_layer` (MOUSE)、`mona2_r.overlay` の `scroller` → `layers` (SCROLL)、`mona2_r.conf` の `RGBLED_WIDGET_LAYER_*_COLOR` を必ず同時に更新する
- 接続先とホームの対応は keymap 先頭の `BTn_HOME` で決める。接続先の切り替えは `&bt BT_SEL` を直接置かず `&bt_home_N` を使う
- BT管理 (接続先切り替え, BT_CLR, BT_CLR_ALL) は BT_TAB に集約。独立BTレイヤーは作らない
- ホームの RC(2,5) 位置 (左手 Row2 の右端キー) は `&trans` とする

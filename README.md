# XXX株式会社 法人向け営業コンサルティングLP（確認用プレビュー）

## ファイル
- `index.html`：HTML・CSS・JSをまとめた1ファイル。ビルド不要
- `assets/koide-hero-800 / 1200 / 1600.webp`：写真A（画面幅に応じて読み込み）
- `assets/koide-portrait.webp`：写真B（x=104, y=10, 216×270でトリミング）

## 公開前に差し替え・確認する項目
1. 「XXX」：社名（ヘッダー、フッター、©、title、meta description）、所在地、設立
2. フォーム送信先：`index.html` 末尾の `SITE_CONFIG.formEndpoint`
3. 個人情報の取り扱いページ：`SITE_CONFIG.privacyPolicyUrl`（設定するとフッターの文字がリンクになる）
4. 写真・経歴の掲載可否：写真A・B、肩書「株式会社SCOグループ 元常務取締役」、経歴、ドルトムント協業の事例（SCOグループ側の了承を含む）
5. 支援メニュー・ご相談の流れ：今回は事業案。確定した内容に差し替え
6. 公開時に `<meta name="robots" content="noindex, nofollow">` を削除

## フォームの動き
- 送信先が "XXX" の間は外部送信しない。入力確認後に「確認用プレビューです。…」を表示
- 送信先を設定すると、`company / name / email / message` を FormData で POST
- HTTP 2xx のときだけ受付成功の文言を表示してフォームを空にする。それ以外、通信エラー、20秒タイムアウトは送信失敗（入力は保持）
- 送信中はボタンを「送信中…」にして二重送信を止める
- 送信先サービスの仕様（応答の形式、CORS）によっては成功判定の調整が必要

## 計測（dataLayer / GTM）
| イベント | 内容 |
|---|---|
| `cta_click` | `cta_location`: header / hero / services |
| `form_start` | 最初の入力時に1回 |
| `form_submit_success` | サーバーが受け付けたときのみ（主指標） |
| `form_submit_error` | 送信失敗 |
| `form_validation_error` | `error_fields`: 項目キーのみ（例 company,email） |

入力値（会社名・氏名・メールアドレス・相談内容）はどのイベントにも含めない。

## 原稿以外に入れている表示
- フォーム項目名の横の「必須」ラベル
- ご相談の流れの工程番号（1〜3、読み上げ対象外）

## 改行の制御
文節の切れ目に `<wbr>` を入れ、`word-break: keep-all` で単語の途中で改行しないようにしている。文章を差し替えるときは、文節の切れ目に `<wbr>` を入れる（入れないと、行に収まらない場合に任意の位置で折り返す）。

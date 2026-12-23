# hugo-Myblog Memo

この README は、このブログで記事を書くときに見返す用のメモです。  
Hugo や PaperMod の一般説明ではなく、このリポジトリで実際に使う書き方だけをまとめています。

## 起動と投稿

### ローカル起動

- `.\run.ps1`
  - 通常のローカル起動
- `.\runDraft.ps1`
  - 下書き記事も含めて確認したいとき
- `.\runIgnoreCache.ps1`
  - キャッシュの影響を避けて表示確認したいとき

補足:

- これらのスクリプトはローカル確認用に `http://localhost:1313/` を使う
- 本番の `baseURL` は `hugo.toml` に残してあるので、デプロイ設定はそのままでよい
- スクリプトを書き換えたあとに反映されない場合は、いったん起動中の Hugo サーバーを止めてから再実行する

### 新しい記事を作る

- `.\post.ps1 -name "my-post-name"`
- `.\post.ps1 -name "my-post-name" -type "tech"`
- `.\post.ps1 -name "my-waymark-name" -type "waymark" -bilingual`

例:

```powershell
.\post.ps1 -name "float-notes"
.\post.ps1 -name "ff14-memo" -type "game"
.\post.ps1 -name "m8s-waymark" -type "waymark" -bilingual
```

これで `content/posts/float-notes.md` が作られる。

`-type` で使えるテンプレート:

- `default`
  - いちばん素のテンプレート
- `tech`
  - 技術記事向け。TOC を出しやすい
- `game`
  - ネトゲ記事向け。準備や手順を書きやすい
- `memo`
  - 短めのメモ向け
- `waymark`
  - FFXIV Waymark Presets シリーズ向け。画像とコードを繰り返し並べやすい

## 記事 Front Matter

よく使う項目:

```toml
+++
title = "記事タイトル"
date = 2026-04-04T12:00:00+09:00
draft = false
description = "一覧や OGP に使いたい短い説明"
categories = ["Programming"]
tags = ["Hugo", "メモ"]
series = ["コンピューターで計算する"]
showtoc = true
tocopen = true
math = false
+++
```

補足:

- `draft = true` にすると通常ビルドでは出ない
- `showtoc = true` で目次表示
- `tocopen = true` で目次カード自体を最初から開く
- `math = true` で KaTeX / Mermaid 関連の読み込みが有効になる
- `description` は一覧・検索・OGP で効く
- `series` を付けると関連記事や一覧でまとまりを出しやすい

### 記事タイプ別の使い分け

- `default`
  - いちばん素の状態から書きたいとき
- `tech`
  - 技術解説、数式、コード、比較、手順が入りやすい記事向け
- `game`
  - ネトゲ攻略、設定メモ、マクロ記事向け
- `memo`
  - 短めのメモや雑記向け

書き始めの目安:

- 技術記事なら `description`, `series`, `showtoc`, `math` を先に決める
- ゲーム記事なら `showtoc = true` と `update_note`, `steps`, `faq` が相性よい
- メモ記事なら `showtoc = false` のまま短くまとめると収まりやすい
- FFXIV Waymark Presets 記事なら `-type waymark -bilingual` で日本語 / 英語の雛形をまとめて作れる

## FFXIV Waymark Presets 記事テンプレート

FFXIV Waymark Presets シリーズ用に、専用 archetype を用意している。

生成される記事タイトルは `[FFXIV Waymark Presets] タイトル` の形式を前提にしている。  
このテンプレートで作成した記事は、`FFXIV Waymark Presets` シリーズの記事として扱う。

### 日本語だけ作る

```powershell
.\post.ps1 -name "m8s-waymark" -type "waymark"
```

### 日本語と英語をまとめて作る

```powershell
.\post.ps1 -name "m8s-waymark" -type "waymark" -bilingual
```

これで次の 2 ファイルが作られる。

- `content/posts/m8s-waymark.md`
- `content/posts/m8s-waymark.en.md`

テンプレートの構成は次の形。

- 記事の概要
- 導入方法
  - 目的別の小見出しで分ける
- `見出し -> 画像 -> コードブロック`
- `見出し -> 画像 -> コードブロック`
- `見出し -> 画像 -> コードブロック`
- 補足

FFXIV Waymark Presets 記事では、導入方法を 1 つにまとめるより、目的別に分けると書きやすい。

- `まず 1 つだけ試したい場合`
- `複数のコンテンツをまとめて使いたい場合`
- `まず配置だけ確認したい場合`

必要ならこの小見出しを、記事ごとの実情に合わせて増減してよい。

画像は通常の Markdown 画像で十分。

```md
![P1 preset](/images/posts/waymark/m8s-p1.png)
```

コードブロックは `json` や `text` で置く。

~~~md
```json
{
  "Name": "M8S P1",
  "MapID": 0
}
```
~~~

コンテンツが多いときは、`## コンテンツ名` をそのまま増やしていけばよい。

## シリーズ / カテゴリの説明メモ

シリーズ一覧やカテゴリ一覧の説明文は `data/taxonomy_notes.toml` で管理している。  
個別のシリーズやカテゴリの紹介を足したいときは、同じ形式で追記すればよい。

```toml
[series."シリーズ名"]
description = "このシリーズで何を扱うか"

[categories."カテゴリ名"]
description = "このカテゴリにどんな記事が入るか"
```

補足:

- `overview` は一覧ページ全体の説明
- 同名の `series` / `categories` があると一覧カードにも説明が出る
- `series` を追加したら、記事の `series = ["..."]` と名前を揃える

## Callout

このブログでは Hugo の alert blockquote を使って callout を出せる。

使える種類:

- `note`
- `tip`
- `important`
- `warning`
- `caution`

### 通常の callout

```md
> [!NOTE] 補足
> この部分は note として表示される。
```

```md
> [!TIP] コツ
> ちょっとしたコツや補足を書く。
```

### 折りたたみできる callout

`[!TYPE]+` で最初から開く、`[!TYPE]-` で最初は閉じる。

```md
> [!IMPORTANT]+ 先に読んでおく
> 最初から開いた状態で表示される。
```

```md
> [!WARNING]- 注意
> クリックするまで閉じた状態にしておける。
```

## Quick Summary / 記事末尾まとめ

自動生成は使っていない。  
必要な記事だけ shortcode で手動挿入する。

### Quick Summary

```md
{{< summary title="Quick Summary" >}}
- この記事でわかること
- 先に知っておくと楽なこと
- 読みどころ
{{< /summary >}}
```

`title` を省略すると `Quick Summary` になる。

### 記事末尾のまとめ

```md
{{< article_points title="この記事でやったこと" >}}
- 基本概念を整理した
- 実例を確認した
- 実装例を載せた
{{< /article_points >}}
```

## 折りたたみブロック

長くなりすぎる補足は `collapse` shortcode を使える。

```md
{{< collapse summary="補足を開く" >}}
ここに長めの補足を書く。
{{< /collapse >}}
```

## マーカー風の下線

色付きマーカーで下線を引くような強調は `marker` shortcode を使う。

```md
{{< marker >}}ここをやわらかく強調{{< /marker >}}
```

色を変える場合:

```md
{{< marker color="pink" >}}桜っぽい強調{{< /marker >}}
{{< marker color="yellow" >}}黄色マーカー{{< /marker >}}
{{< marker color="mint" >}}ミント系{{< /marker >}}
{{< marker color="blue" >}}青系{{< /marker >}}
{{< marker color="lavender" >}}ラベンダー系{{< /marker >}}
```

使える色:

- `pink`
- `sakura`
- `yellow`
- `mint`
- `blue`
- `lavender`

## ステップ表示

手順をカード風に並べたいときは `steps` shortcode を使う。

```md
{{< steps >}}
1. 最初にここを確認する
2. 次に設定を変える
3. 最後に結果を見る
{{< /steps >}}
```

## インラインバッジ

短い補足ラベルは `badge` shortcode を使う。

```md
{{< badge >}}おすすめ{{< /badge >}}
{{< badge tone="mint" >}}初心者向け{{< /badge >}}
{{< badge tone="blue" >}}補足{{< /badge >}}
```

## 比較ボックス

左右比較したいときは `compare` shortcode を使う。  
左右の本文は `<!--split-->` で区切る。

```md
{{< compare left="メリット" right="デメリット" >}}
- 直感的
- 導入しやすい
<!--split-->
- 細かい調整は苦手
- 慣れが必要
{{< /compare >}}
```

## 区切りラベル

章内で小さな区切りを入れたいときは `section_label` を使う。

```md
{{< section_label >}}ここから実装{{< /section_label >}}
{{< section_label tone="blue" >}}補足{{< /section_label >}}
```

## FAQ

よくある質問を折りたたみで置きたいときは `faq` を使う。

```md
{{< faq q="これは初心者でも使えますか？" >}}
使えます。まずは基本形だけ試すのがおすすめです。
{{< /faq >}}
```

最初から開く場合:

```md
{{< faq q="注意点は？" open="true" >}}
ここに注意点を書く。
{{< /faq >}}
```

## 更新メモ

記事途中や記事末尾に更新履歴を置くなら `update_note` を使う。

```md
{{< update_note date="2026-04 更新" >}}
- 手順を最新化
- 説明を少し追記
{{< /update_note >}}
```

## 参照リンクカード

関連記事や外部リンクは `linkcard` で見やすくできる。

```md
{{< linkcard
  url="/posts/example/"
  title="関連記事タイトル"
  desc="この記事の前提や補足を読むならこちら。"
  meta="Related"
/>}}
```

`linkcard` は self-closing なので、`{{< /linkcard >}}` のような閉じタグは不要。  
このブログでは複数行の named parameter を安定して書くために、最後は `/>}}` にしている。

外部リンクでも同じように使える。

## 用語カード

短い用語説明は `term_card` を使う。

```md
{{< term_card term="DPS" >}}
Damage Per Second の略。火力役の総称として使うこともある。
{{< /term_card >}}
```

## 数式

Front Matter で `math = true` を付ける。

インライン:

```md
$a^2 + b^2 = c^2$
```

ディスプレイ数式:

```md
$$
\int_0^1 x^2 dx = \frac{1}{3}
$$
```

```md
\[
f(x) = x^2 + 1
\]
```

## Mermaid

`math = true` を付けたうえで、コードフェンスに `mermaid` を指定する。

~~~md
```mermaid
flowchart TD
    A[Start] --> B[Process]
    B --> C[End]
```
~~~

Mermaid は専用カード風の見た目になる。

## YouTube

YouTube の埋め込みは Hugo の `youtube` shortcode を使える。

```md
{{< youtube id="hvS1OUmKifI" >}}
```

補足:

- `id` には動画URLそのものではなく、YouTube の動画IDを入れる
- `https://www.youtube.com/watch?v=hvS1OUmKifI` なら `hvS1OUmKifI`
- 記事内で動画を補足資料として置くときに便利
- 読みやすさを優先するなら、動画の前後に一言説明を入れると流れが自然になる

## コードブロック

普通の fenced code block を使えばよい。

~~~md
```python
print("hello")
```
~~~

補足:

- 言語ラベルは自動で付く
- 長いコードは自動で折りたたみ対象になることがある
- コピーボタンも付く

## 画像

### Markdown 画像

通常の Markdown 画像でよい。

```md
![説明文](/images/example.png)
```

画像はライトボックス対応。  
キャプションを強めたい場合は figure shortcode も使える。

### Figure shortcode

```md
{{< figure
  src="/images/example.png"
  caption="図1. この図の説明"
>}}
```

### 2枚比較

2枚比較:

```md
{{< compare_images
  left="/images/before.png"
  right="/images/after.png"
  leftCaption="変更前"
  rightCaption="変更後"
>}}
```

### ギャラリー

ギャラリー:

```md
{{< gallery columns="2" >}}
  {{< gallery_item src="/images/a.png" caption="画像A" >}}
  {{< gallery_item src="/images/b.png" caption="画像B" >}}
{{< /gallery >}}
```

### 横並び2枚＋全体キャプション

横並び2枚＋全体キャプション:

```md
{{< image_row
  left="/images/a.png"
  right="/images/b.png"
  leftCaption="左"
  rightCaption="右"
  caption="同じテーマの2枚を並べて見せたいとき"
>}}
```

### 縦長画像

縦長画像をすっきり置く:

```md
{{< portrait_image
  src="/images/portrait.png"
  alt="縦長画像"
  caption="縦長の図やスクリーンショット向け"
  width="420"
>}}
```

補足:

- 通常の Markdown 画像は lazy load と軽いサイズヒント付き
- `gallery_item` や `compare_images` も lazy load 済み
- `image_row` は2枚を1組で見せたいときに便利
- `portrait_image` は縦長画像が大きくなりすぎるのを防ぎやすい
- 画像が多い記事でも、本文の流れを止めにくいようにしてある

## 表

通常の Markdown table でよい。  
狭い表は中央寄せ、広い表は必要に応じて横スクロールまたは折り返しで表示されるよう調整済み。

書き方の指定は要らない。表の種類は、ビルド時にセルの文字数から自動で決まる。

| セル | 目安（全角の文字数） | PC（769px以上） | スマートフォン |
|---|---|---|---|
| `cell-short` | 5字まで、または数式だけ | 折り返さない | 折り返さない |
| `cell-medium` | 9字まで | 折り返さない | 単語の境目で折り返す |
| `cell-long` | それより長い | 単語の境目で折り返す | 単語の境目で折り返す |

7列以上の表には `table-dense` が付き、余白を詰める。それでも収まらない表だけが横スクロールになる。

### しくみ

- `layouts/_default/_markup/render-table.html`: セルの種類を付ける
- `assets/css/common/post-single.css` の「表」: 幅、折り返し、列の最低幅
- `assets/js/post-enhancements.js` の `addTableBreaks`: 日本語の単語の境目に `<wbr>` を入れる（`Intl.Segmenter`）。使えないブラウザーでは CSS の `auto-phrase` か `normal` で折り返す

### これまでうまくいかなかった理由（2026-12-23 に調査）

テーマの `reset.css` が表に `word-break: keep-all` を付けていて、日本語の文が途中で折り返せなかった。これを変えずに幅だけを調整していたため、直らなかった。

| 時期 | 方法 | 結果 |
|---|---|---|
| 2023年〜2026-04-04 | `display: block` と列の `min-width` | 日本語は折り返せないまま。列の最低幅でさらに広がった |
| 2026-04-04 | `.table-scroll` と `width: max-content` | 短い表は小さくまとまったが、すべての表で折り返しが止まった |
| 2026-05-11 | スクロールバーの装飾とドラッグ操作 | はみ出しは減らない。`scrollbar-gutter` の余白で、少しだけはみ出す表が増えた |

### 今の方式を選んだ理由

65個の表を、幅1366pxと375pxで比べた（下書きを含む。改行の細かい規則は、このあと直している）。

| 案 | はみ出す表（1366 / 375） | 問題 |
|---|---|---|
| 変更前 | 7 / 64 | — |
| `keep-all` だけを外す | 7 / 64 | `max-content` が残るので効果なし |
| `width: auto` だけ | 2 / 50 | 日本語が折り返せない |
| 両方を変える | 0 / 2 | 本文の `break-word` を継承し、英単語も日本語も途中で折れる |
| `word-break: normal` | 2 / 7 | 日本語が単語の途中で折れ、1文字だけの行が多い |
| `auto-phrase` だけ | 2 / 40 | 折り返す場所が少なすぎる |
| 列の幅を均等にする | 2 / 6 | 単語の途中で折れ、短い列が余る |
| **セルの種類 + 単語の境目（採用）** | **1 / 13** | 単語の途中では折れない |

最終版は、記事の追記後の80個で、1366pxでは1個、375pxでは23個がはみ出す（変更前は69個のうち7個と65個）。23個のうち15個は技名の長い `dsr_pre_p1_vault` の表。技名を途中で折ればはみ出しは減るが、読みにくいので折らない。

注意点:

- 辞書にないカタカナの名前は、でたらめな位置で区切られる（「ライ｜ンズ｜ステップ」）。そのため、カタカナの連続は最後の語の前だけで折る
- `<wbr>` は `white-space: nowrap` の中でも改行する。折り返さないセルでは消す
- 確認したのは Chromium 系（Edge）だけ。Firefox と Safari では確認していない

## 記事を書くときのおすすめ

- 長い記事は最初に `summary` を置く
- 注意書きは callout を使う
- 補足が長いなら `collapse` を使う
- 数式や Mermaid を使う記事は `math = true`
- 章立てを分かりやすくすると TOC が活きる
- コードが多い記事は h2 / h3 を素直に切ると読みやすい

### 実戦サンプル

- `content/posts/sample-tech-article.md`
  - 技術記事向けの実戦寄りサンプル
- `content/posts/sample-game-article.md`
  - ゲーム記事向けの実戦寄りサンプル
- `content/posts/shortcode-showcase.md`
  - shortcode の見た目確認用ドラフト

いずれも `draft = true` なので `.\runDraft.ps1` で確認する。

確認URLの例:

- `http://localhost:1313/posts/sample-tech-article/`
- `http://localhost:1313/posts/sample-game-article/`
- `http://localhost:1313/posts/shortcode-showcase/`

新規作成時の目安:

- 技術記事を書くなら `.\post.ps1 -name "my-tech-note" -type "tech"`
- ゲーム記事を書くなら `.\post.ps1 -name "my-game-note" -type "game"`
- 最初はサンプル記事を見ながら、不要な装飾を削っていくほうが早い

## よくある確認ポイント

- ローカルなのに本番URLへ飛ぶ
  - 起動中の古い Hugo サーバーを止めてから `run.ps1` / `runDraft.ps1` を再実行する
- TOC を出したい
  - `showtoc = true`
- 数式が表示されない
  - `math = true` を付ける
- 下書きが見えない
  - `.\runDraft.ps1` を使う

## 関連ファイル

- `hugo.toml`
  - サイト全体の設定
- `post.ps1`
  - 新規記事作成
- `run.ps1`
  - 通常起動
- `runDraft.ps1`
  - Draft込みで起動
- `runIgnoreCache.ps1`
  - キャッシュ無視で起動
- `layouts/shortcodes/summary.html`
  - Quick Summary 用
- `layouts/shortcodes/article_points.html`
  - 記事末尾まとめ用
- `layouts/shortcodes/collapse.html`
  - 折りたたみ用

## 多言語記事

英語版の記事を作るときは、同じ basename に `.en.md` を付ける。

例:

```text
content/posts/float.md
content/posts/float.en.md
```

英語版の companion 記事では、冒頭に `ai_translation_notice` shortcode を置いておくと、AI翻訳であることが分かりやすい。

```md
{{< ai_translation_notice source="/posts/float/" >}}
This page is an AI-translated English edition of the original Japanese article.
{{< /ai_translation_notice >}}
```

補足:

- `source` には日本語側の記事 URL を入れる
- 公開済みの記事だけ英語版を作り、ドラフトは必要になるまで後回しでよい
- 日本語記事と英語記事で basename を揃えると Hugo の translation link が効く

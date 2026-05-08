## プロジェクト概要

静的 HTML + SCSS を使ったフロントエンド開発のスターターテンプレートです。
Prettier・Stylelint・ESLint・Markuplint を用いてコード品質を統一し、npm scripts で SCSS を自動コンパイルします。
PostCSS / autoprefixer によるベンダープレフィックス自動付与にも対応しています。

**主な使用技術:** jQuery 3.7.1（CDN）, Sass, PostCSS, autoprefixer, Prettier, Stylelint, ESLint, Markuplint

## コーディング規約

### 基本ルール

- 文字コード: UTF-8
- 改行コード: LF
- インデント: スペース 2 つ
- ファイル末尾: 改行を必ず入れる
- 行末の空白: 削除する（Markdown は除く）

### フォーマット

#### Prettier（HTML / CSS / SCSS / JS）

| 設定項目   | 値               |
| ---------- | ---------------- |
| セミコロン | あり             |
| クォート   | シングルクォート |
| タブ幅     | 2                |
| 末尾カンマ | ES5 準拠         |
| 最大行長   | 100 文字         |
| 改行コード | LF               |

保存時に自動フォーマットが実行されます（`editor.formatOnSave: true`）。

#### Stylelint（SCSS）

- プロパティは **SMACSS 順序** で記述する（`stylelint-config-property-sort-order-smacss`）
- セレクターは BEM 記法に従う: `block__element--modifier`
  - 使用できる文字: 小文字英数字・ハイフン
  - 例: `.card__title--active`
- ネストの深さは最大 3 階層まで
- 保存時に自動修正が実行されます（`source.fixAll.stylelint`）
- スペース・インデント等のスタイルルールは `@stylistic/stylelint-plugin` で管理

#### ESLint（JS）

- `no-var: error`、`eqeqeq: error` が有効
- `no-undef: off` のため jQuery などのグローバルは未定義エラーにならないが、タイポも検出されない
- 保存時に自動修正が実行されます（`source.fixAll.eslint`）

### SCSS

- 編集するファイルは `development/css/style.scss` のみ
- `development/css/style.css` は npm scripts（Sass + PostCSS）が自動生成するため直接編集しない
- CSS カスタムプロパティ（変数）は `:root` で定義する
- ベンダープレフィックスは autoprefixer が付与するため手書き禁止（`appearance`, `text-size-adjust` は例外）
- `!important` は Utility レイヤーのみ許容（それ以外は禁止）

### npm scripts

| スクリプト           | 内容                                                        |
| -------------------- | ----------------------------------------------------------- |
| `npm run sass`       | 1回コンパイル・展開形式・ソースマップなし・autoprefixer適用 |
| `npm run sass:dev`   | 監視・展開形式・ソースマップあり（autoprefixer未適用）      |
| `npm run sass:map`   | 1回コンパイル・展開形式・ソースマップあり・autoprefixer適用 |
| `npm run sass:build` | 1回コンパイル・展開形式・ソースマップなし・autoprefixer適用 |
| `npm run sass:prod`  | 1回コンパイル・minify・ソースマップなし・autoprefixer適用   |
| `npm run lint`       | ESLint チェック                                             |
| `npm run lint:fix`   | ESLint 自動修正                                             |
| `npm run lint:css`   | Stylelint チェック                                          |
| `npm run lint:css:fix` | Stylelint 自動修正                                        |
| `npm run lint:html`    | Markuplint チェック（HTML）                                 |
| `npm run lint:html:fix` | Markuplint 自動修正（HTML）                                |
| `npm run lint:html:ci` | Markuplint CI 向け出力（GitHub Actions format）             |
| `npm run format`     | Prettier 書き込み（JS/CSS/SCSS/HTML/JSON）                  |
| `npm run format:check` | Prettier チェックのみ                                     |

### クラス命名規則（MindBEMding）

BEM（Block Element Modifier）の MindBEMding 記法に従う。

#### 構造

| 種別     | 記法                   | 例                     |
| -------- | ---------------------- | ---------------------- |
| Block    | `.block`               | `.card`                |
| Element  | `.block__element`      | `.card__title`         |
| Modifier | `.block--modifier`     | `.card--featured`      |
|          | `.block__el--modifier` | `.card__title--active` |

#### ルール

- 単語の区切りはハイフン（`-`）を使う: `.site-header`, `.nav-item`
- Element・Modifier は Block を起点とする（Element の Element は作らない）
  - NG: `.card__body__title` → OK: `.card__title`
- Modifier 単体では使わず、必ず Block / Element と併用する
  - NG: `<div class="--active">` → OK: `<div class="card card--active">`
- JS から参照するクラスには `js-` プレフィックスを付け、スタイルには使用しない: `.js-toggle`

### FLOCSS

FLOCSS（Foundation / Layout / Object）の考え方でスタイルを分類する。

#### レイヤー構成

| レイヤー       | 役割                                             | 例                         |
| -------------- | ------------------------------------------------ | -------------------------- |
| **Foundation** | リセット・基底スタイル（セレクター指定なし）     | `html`, `body`, `*`        |
| **Layout**     | ページのワイヤーフレーム構成                     | `.l-header`, `.l-main`     |
| **Object**     | 再利用可能な UI パターン（3 種に細分）           |                            |
| └ Component    | 最小単位の UI パーツ（BEM で命名）               | `.c-button`, `.c-card`     |
| └ Project      | 複数 Component を組み合わせたプロジェクト固有 UI | `.p-hero`, `.p-article`    |
| └ Utility      | 補助的な単一スタイル（`!important` 許容）        | `.u-hidden`, `.u-mt-8`     |
| **Page**       | ページ固有のスタイル（特定ページだけに適用）     | `.top`, `.about`           |

#### プレフィックスルール

| プレフィックス | 対象レイヤー |
| -------------- | ------------ |
| `l-`           | Layout       |
| `c-`           | Component    |
| `p-`           | Project      |
| `u-`           | Utility      |

#### ルール

- 上位レイヤーは下位レイヤーに依存しない（Foundation → Layout → Object → Page の順）
- Component は他の Component に依存しない
- Utility の `!important` は唯一の例外として許容する
- Page は特定ページのみに適用し、汎用スタイルは Object に切り出す

### HTML

- インデントはスペース 2 つ
- 属性値はダブルクォートで囲む
- 空要素の末尾スラッシュは省略する（例: `<img src="..." alt="...">`）

### Markuplint

`markuplint.config.js` により HTML の静的解析を実施する。

#### 適用ルール

| ルール | 設定 | 内容 |
| --- | --- | --- |
| `markuplint:recommended` | extends | 推奨ルールセットを一括適用 |
| `attr-value-quotes` | error / double | 属性値はダブルクォート必須 |
| `id-duplication` | true | 重複 ID を禁止 |
| `required-attr` (img) | error / src, alt | img に src・alt 必須 |
| `required-attr` (script) | false | script 要素は無効化 |

#### パスにスペースが含まれる環境

markuplint v4 には、プロジェクトパスにスペースが含まれると JSON プリセット読み込みが失敗する既知バグがある（`%20` デコード漏れ）。
本プロジェクトは `patch-package` で `@markuplint/file-resolver@4.18.1` にパッチを適用して回避している。
パッチは `patches/@markuplint+file-resolver+4.18.1.patch` に格納されており、`npm install` 実行時に自動適用される。

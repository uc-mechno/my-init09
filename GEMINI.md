# プロジェクト・コンテキスト: my-init09

このドキュメントは、`my-init09` プロジェクトに携わる AI エージェントや開発者のための重要な情報をまとめたものです。

## プロジェクト概要

`my-init09` は、HTML、SCSS、および JavaScript (jQuery) を使用した静的フロントエンド開発のためのスターターテンプレートです。厳格なリンティングとフォーマットによるコード品質の維持、および構造化された CSS アーキテクチャの採用を重視しています。
my-init08 の Markuplint 機能を統合し、HTML の静的解析を追加しています。

### 主要技術
- **HTML5**: 標準マークアップ。Markuplint による静的解析を適用。
- **Sass (SCSS)**: CSS プリプロセッサ。
- **PostCSS / Autoprefixer**: ベンダープレフィックス付与のための CSS 後処理。
- **jQuery (3.7.1)**: フロントエンド JavaScript ライブラリ (CDN 経由で読み込み)。
- **ESLint**: JavaScript リンター。
- **Stylelint**: SMACSS に基づくプロパティ順序制御を備えた SCSS リンター。
- **Prettier**: HTML、CSS、SCSS、JS、JSON のコードフォーマッター。
- **Markuplint**: HTML の静的解析リンター（`markuplint:recommended` ベース）。
- **patch-package**: Markuplint のパス空白バグを修正するパッチ管理。

## ディレクトリ構成

```text
my-init09/
├── index.html                 # メインエントリーポイント
├── development/               # ソースファイル
│   ├── css/
│   │   ├── style.scss         # メイン SCSS (こちらを編集)
│   │   └── style.css          # コンパイル済み CSS (直接編集禁止)
│   ├── js/
│   │   └── common.js          # メイン JavaScript
│   └── img/                   # 画像アセット
├── patches/
│   └── @markuplint+file-resolver+4.18.1.patch  # パス空白バグ修正パッチ
├── .github/
│   └── copilot-instructions.md # 詳細なコーディングガイドライン
├── markuplint.config.js       # Markuplint 設定（ESM）
├── eslint.config.js           # ESLint 設定
├── stylelint.config.js        # Stylelint 設定
├── postcss.config.js          # PostCSS 設定
└── package.json               # プロジェクトメタデータとスクリプト
```

## ビルドと実行

### 開発フロー
- **セットアップ**: `npm install` を実行して依存関係をインストールします（`postinstall` で `patch-package` が自動適用されます）。
- **SCSS 監視**: `npm run sass:dev` を実行して `style.scss` を監視し、変更時に `style.css` へコンパイルします。注: このモードではソースマップが含まれますが、autoprefixer は適用されません。
- **一括ビルド**: `npm run sass:build` または `npm run sass` を実行して、autoprefixer 適用済みのコンパイルを一度だけ行います。
- **本番ビルド**: `npm run sass:prod` を実行して、圧縮（minify）されたファイルを出力します。

### リントとフォーマット
- **JS リント**: `npm run lint` (または `npm run lint:fix` で自動修正)。
- **SCSS リント**: `npm run lint:css` (または `npm run lint:css:fix` で自動修正)。
- **HTML リント**: `npm run lint:html` (または `npm run lint:html:fix` で自動修正)。
- **CI 向け HTML リント**: `npm run lint:html:ci`（GitHub Actions format、問題のみ表示）。
- **コードフォーマット**: `npm run format` を実行して、プロジェクト全体に Prettier を適用します。

## 開発規約

### Markuplint（HTML 品質管理）
`markuplint.config.js`（ESM `export default`）でルールを管理します。

- **extends**: `markuplint:recommended` で推奨ルールセットを適用。
- **rules**:
  - `attr-value-quotes`: 属性値をダブルクォートに統一（error）。
  - `id-duplication`: 重複 ID を禁止。
- **nodeRules**:
  - `img` 要素には `src`・`alt` を必須化（required-attr, error）。
  - `script` 要素は `required-attr` を無効化。

#### パスにスペースが含まれる環境での注意
markuplint v4 には、プロジェクトパスにスペースが含まれると JSON プリセット読み込みが失敗する既知問題があります（`%20` デコード漏れ）。
本プロジェクトは `patch-package` で `@markuplint/file-resolver@4.18.1` にパッチを適用して回避しています。
`npm install` 実行時に自動適用されるため、追加作業は不要です。

### CSS アーキテクチャ (FLOCSS)
スタイルは以下のレイヤーに分類されます。
- **Foundation**: リセットスタイルおよび基本スタイル。
- **Layout**: ページの枠組み (プレフィックス: `l-`)。
- **Object**: 再利用可能な UI パーツ。
    - **Component**: 最小単位の UI パーツ (プレフィックス: `c-`)。
    - **Project**: プロジェクト固有の具体的な UI (プレフィックス: `p-`)。
    - **Utility**: 補助的なスタイル (プレフィックス: `u-`, `!important` の使用可)。
- **Page**: ページ固有のスタイル。

### 命名規則 (BEM / MindBEMding)
- **Block**: `.block`
- **Element**: `.block__element`
- **Modifier**: `.block--modifier`
- **JavaScript フック**: JS から操作するクラスには `js-` プレフィックスを付けます (例: `.js-toggle`)。これらのクラスにスタイルを当てないでください。

### SCSS ルール
- **ネスト**: 最大 3 階層までに制限します。
- **プロパティ順序**: SMACSS に従います (`stylelint.config.js` で規定)。
- **変数**: CSS 変数は `:root` で定義します。
- **Autoprefixer**: ベンダープレフィックスを手動で書かないでください (`appearance` と `text-size-adjust` を除く)。

### JavaScript ルール
- **標準**: ES6+ (`let`, `const`, アロー関数) を使用します。
- **グローバル**: jQuery がグローバルで利用可能です。
- **安全性**: 厳密等価演算子 (`===`) の使用を強制します。

詳細なコーディング基準については、`.github/copilot-instructions.md` を参照してください。

# my-init09

静的 HTML + SCSS を使ったフロントエンド開発のスターターテンプレートです。
Prettier・Stylelint・ESLint・Markuplint によるコード品質管理と、npm scripts による SCSS コンパイル環境を備えています。

## 使用技術

| ツール | 用途 |
|---|---|
| Sass | SCSS → CSS コンパイル |
| PostCSS / autoprefixer | ベンダープレフィックス自動付与 |
| jQuery 3.7.1 | フロントエンド JS（CDN） |
| Prettier | コードフォーマッター |
| Stylelint | CSS / SCSS リンター（SMACSS 順序） |
| ESLint | JavaScript リンター |
| Markuplint | HTML 静的解析リンター |
| patch-package | Markuplint パス空白バグ修正パッチの管理 |

## 必要環境

- Node.js 18 以上
- VS Code（推奨拡張機能: Prettier, Stylelint, ESLint, Markuplint）

## セットアップ

```bash
npm install
```

`npm install` 実行時に `postinstall` フックで `patch-package` が自動的に走り、Markuplint のパス空白バグ修正パッチが適用されます。

## npm scripts

### SCSS コンパイル

| スクリプト | 内容 |
|---|---|
| `npm run sass` | 1回コンパイル・展開形式・ソースマップなし・autoprefixer適用 |
| `npm run sass:dev` | 監視・展開形式・ソースマップあり（autoprefixer未適用） |
| `npm run sass:map` | 1回コンパイル・展開形式・ソースマップあり・autoprefixer適用 |
| `npm run sass:build` | 1回コンパイル・展開形式・ソースマップなし・autoprefixer適用 |
| `npm run sass:prod` | 1回コンパイル・minify・ソースマップなし・autoprefixer適用 |

### リント・フォーマット

| スクリプト | 内容 |
|---|---|
| `npm run lint` | ESLint チェック |
| `npm run lint:fix` | ESLint 自動修正 |
| `npm run lint:css` | Stylelint チェック |
| `npm run lint:css:fix` | Stylelint 自動修正 |
| `npm run lint:html` | Markuplint チェック（HTML） |
| `npm run lint:html:fix` | Markuplint 自動修正（HTML） |
| `npm run lint:html:ci` | Markuplint CI 向け出力（GitHub Actions format） |
| `npm run format` | Prettier 書き込み（JS/CSS/SCSS/HTML/JSON） |
| `npm run format:check` | Prettier チェックのみ |

## ディレクトリ構成

```
my-init09/
├── index.html                 # エントリーポイント
├── development/
│   ├── css/
│   │   ├── style.scss         # スタイルシート（編集用）
│   │   └── style.css          # コンパイル済み CSS（自動生成・編集禁止）
│   ├── js/
│   │   └── common.js          # JavaScript（編集用）
│   └── img/
├── patches/
│   └── @markuplint+file-resolver+4.18.1.patch  # パス空白バグ修正パッチ
├── markuplint.config.js       # Markuplint 設定（ESM）
├── .prettierrc                # Prettier 設定
├── stylelint.config.js        # Stylelint 設定
├── eslint.config.js           # ESLint 設定
├── postcss.config.js          # PostCSS 設定（autoprefixer）
└── package.json
```

> `development/css/style.css` は Sass + PostCSS が自動生成するため直接編集しない。

## Markuplint について

`markuplint.config.js`（ESM `export default`）で HTML の静的解析ルールを管理しています。

### 主な設定内容

```js
export default {
  extends: ['markuplint:recommended'],   // 推奨ルールを適用
  rules: {
    'attr-value-quotes': { severity: 'error', value: 'double' }, // ダブルクォート強制
    'id-duplication': true,                                       // 重複 ID 禁止
  },
  nodeRules: [
    { selector: 'img', rules: { 'required-attr': ['src', 'alt'] } }, // img に src/alt 必須
    { selector: 'script', rules: { 'required-attr': false } },       // script は無効化
  ],
};
```

### パスにスペースが含まれる環境での注意

markuplint v4 には、プロジェクトパスにスペースが含まれると JSON プリセット読み込みが失敗する既知バグがあります（`%20` デコード漏れ）。
本プロジェクトは `patch-package` で `@markuplint/file-resolver@4.18.1` にパッチを適用して回避しています。
`npm install` 時に自動適用されるため追加作業は不要です。

## 開発フロー

1. `npm run sass:dev` を実行すると `style.scss` の変更が `style.css` に自動反映されます（監視モード）。
2. 本番向けには `npm run sass:prod`、ソースマップ付きには `npm run sass:map` を使用します。
3. ファイル保存時に Prettier によるフォーマットと Stylelint / ESLint による自動修正が実行されます。
4. HTML 品質は `npm run lint:html` で確認できます。

## コーディング規約

詳細は [.github/copilot-instructions.md](.github/copilot-instructions.md) を参照してください。

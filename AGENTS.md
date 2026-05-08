# AGENTS.md

このリポジトリで作業するエージェント向けの補足情報です。

## 技術スタック

- **フロントエンド:** 静的 HTML（`index.html`）
- **スタイル:** SCSS → Sass CLI + PostCSS/autoprefixer → CSS
- **JS:** バニラ JS + jQuery 3.7.1（CDN）
- **リント/フォーマット:** ESLint（flat config）・Stylelint・Prettier・Markuplint
- `package.json` は `"type": "module"` — 全設定ファイルは `export default` 形式

## ファイル構成の注意点

| ファイル | 扱い |
| --- | --- |
| `development/css/style.scss` | **編集対象**（SCSS ソース） |
| `development/css/style.css` | **自動生成・編集禁止**（gitignore済み） |
| `development/js/common.js` | JS 編集対象 |
| `index.html` | エントリーポイント（静的 HTML） |
| `markuplint.config.js` | Markuplint 設定（ESM 形式） |
| `patches/@markuplint+file-resolver+4.18.1.patch` | markuplint のパス空白バグ修正パッチ |

> `style.css` は Sass + PostCSS が生成するため、直接編集しても次のコンパイルで上書きされる。

## 主要コマンド

```bash
# 依存関係のインストール（postinstall で patch-package が自動適用される）
npm install

# SCSS コンパイル（本番向け）
npm run sass        # 1回・展開・ソースマップなし・autoprefixer適用
npm run sass:prod   # 1回・minify・ソースマップなし・autoprefixer適用
npm run sass:dev    # 監視・展開・ソースマップあり（autoprefixer未適用）

# JS リント
npm run lint        # ESLint チェック
npm run lint:fix    # ESLint 自動修正

# SCSS リント
npm run lint:css        # Stylelint チェック
npm run lint:css:fix    # Stylelint 自動修正

# HTML リント
npm run lint:html       # Markuplint チェック
npm run lint:html:fix   # Markuplint 自動修正
npm run lint:html:ci    # CI 向け出力（GitHub Actions format、問題のみ表示）

# フォーマット
npm run format        # Prettier 書き込み（JS/CSS/SCSS/HTML/JSON）
npm run format:check  # Prettier チェックのみ
```

テストコマンドは存在しない。

## Markuplint について

`markuplint.config.js` で HTML の静的解析を設定する。`markuplint:recommended` を基底に以下のカスタマイズを適用。

- `attr-value-quotes`: 属性値はダブルクォート必須（error）
- `id-duplication`: 重複 ID を禁止
- `required-attr`: `img` 要素には `src`・`alt` を必須化、`script` 要素は無効化

### パスにスペースが含まれる環境での注意

markuplint v4 には、プロジェクトパスにスペースが含まれると JSON プリセット読み込みが失敗する既知バグがある。
本プロジェクトは `patch-package` で `@markuplint/file-resolver@4.18.1` にパッチを適用して回避している（`patches/` ディレクトリに格納）。
`npm install` 時に自動適用されるため、追加作業は不要。

## コーディング規約

### クラス命名（MindBEMding + FLOCSS）

Stylelint で BEM パターン `^[a-z0-9-]+(__[a-z0-9-]+)?(--[a-z0-9-]+)?$` を強制。

| プレフィックス | 対象 | 例 |
| --- | --- | --- |
| `l-` | Layout | `.l-header` |
| `c-` | Component | `.c-button` |
| `p-` | Project | `.p-hero` |
| `u-` | Utility | `.u-hidden` |
| `js-` | JSフック | `.js-toggle`（スタイル付与禁止） |

- Element の Element は禁止: `.card__body__title` → `.card__title`
- `!important` は Utility レイヤーのみ許容
- ベンダープレフィックスは autoprefixer が付与するため手書き禁止（`appearance`, `text-size-adjust` は例外）

### SCSS

- ネスト最大 3 階層
- プロパティ順序は SMACSS（`stylelint-config-property-sort-order-smacss`）
- CSS カスタムプロパティ（変数）は `:root` で定義

### Prettier 設定（`.prettierrc`）

シングルクォート・セミコロンあり・タブ幅 2・最大行長 100・末尾カンマ ES5・LF

### HTML

- 属性値はダブルクォート（Markuplint で強制）
- 空要素の末尾スラッシュ省略（例: `<img src="..." alt="...">`）
- `img` 要素には `src`・`alt` が必須（Markuplint で強制）
- 重複 ID は禁止（Markuplint で強制）

## ESLint 注意点

- `no-undef: off` のため jQuery などのグローバルは未定義エラーにならないが、タイポも検出されない
- `no-var: error`、`eqeqeq: error` が有効

## 参考

詳細なコーディング規約は `.github/copilot-instructions.md` を参照。

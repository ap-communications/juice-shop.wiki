# Welcome to the juice-shop wiki!

# # このリポジトリについて

このリポジトリはOWASPが公開している脆弱性を体験するためのリポジトリ [[text](url)](https://github.com/juice-shop/juice-shop) をForkし、GitHub Advanced Securityの各種機能を簡単に体感できるように一部を修正したものです。

オリジナルは本リポジトリの [[text](url)](https://github.com/ap-communications/juice-shop/tree/master) の内容、そこから [[text](url)](https://github.com/ap-communications/juice-shop/tree/demo) を作成し修正を加えています。

## オリジナルからの変更点

以下の変更を加えています。

- デフォルトブランチを demo に変更
- 本リポジトリを Template Repository に設定
- wiki を有効化
- .github フォルダの一部の機能・フォルダを変更
  - .github/ISSUE_TEMPLATE を .github/originail.ISSUE_TEMPLATE に名称変更し、ISSUE_TEMPLATE の機能を無効化
  - .github/workflows を .github/original.workflows に名称変更し、GitHub Actionの全ワークフローを無効化
  - .github/CODEOWNERS を .github/original.CODEOWNERS に名称変更
  - .github/PULL_REQUEST_TEMPLATE.md を .github/original.PULL_REQUEST_TEMPLATE に名称変更し機能を無効化
- .npmrc のpackage-lockの設定を `false` から `true` に変更
- .gitignore 内の package-lock.json をコメントアウトし、登録可能に
- `npm install` を実行し、 package-lock.json をリポジトリに登録

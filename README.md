<!-- nagiyu-template から作ったリポジトリの README の雛形。リポジトリ名と説明を書き換えて使う -->

# リポジトリ名

<!-- このリポジトリが何かを書く -->

運用ルール・skill・agent・docs の正本は [nagiyu-platform](https://github.com/nagiyu/nagiyu-platform) にある。

## 作った直後にやること

<!-- やり終えたら、この節は消す -->

### テンプレートから作るとき

- 「Include all branches」はオフのままにする。オンにすると、ブランチどうしの履歴がつながらず、`develop` から `master` への PR を作れなくなる
- 作ったら、`develop` から `master` を切る

### GitHub の設定

- Settings → General
  - Default branch を `develop` にする
  - Pull Requests → Automatically delete head branches を ON にする
- Settings → Rules → Rulesets で、ブランチの保護を設定する

### ファイル

- `README.md` の、リポジトリ名と説明を書き換える
- `CLAUDE.md` の「このリポジトリ固有のこと」を埋める
- `CODEOWNERS` を見直す
- 必要に応じて、`.github/pull_request_template.md` にそのリポジトリ向けの項目を足す

## ブランチとリリース

> nagiyu-template 自体は版を持たず、`develop` だけを持つ (`master` は無い)。テンプレートから作ったリポジトリでは、この注記を消す

- 既定のブランチは `develop`
- 配るものを変える変更は、Issue のマイルストーンの版の `integration/vX.Y.Z` へ PR で入れる。`integration/vX.Y.Z` が無ければ、`develop` から切る
- 配るものを変えない変更 (docs など) は、作業ブランチから `develop` へ PR で入れる
- リリースは、`integration/vX.Y.Z` の上で版を上げ、`integration/vX.Y.Z` から `develop` へ、`develop` から `master` へ PR で出す。`release/vX.Y.Z` は使わない
- 考え方は nagiyu-platform の [ブランチの規約](https://github.com/nagiyu/nagiyu-platform/blob/develop/docs/platform/rules/branching.md) と同じ

## ライセンス

MIT と Apache-2.0 のどちらかを選んで使える (`MIT OR Apache-2.0`)。

- [MIT License](./MIT_LICENSE)
- [Apache License 2.0](./Apache_LICENSE)

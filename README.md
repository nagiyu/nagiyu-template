# nagiyu-template

nagiyu のすべてのリポジトリの土台になる、基底のテンプレート。
reusable workflow のリポジトリ、パッケージ用のテンプレート、サービス用のテンプレートは、ここから作る。

運用ルール・skill・agent・docs の正本は [nagiyu-platform](https://github.com/nagiyu/nagiyu-platform) にあり、このテンプレートには持たせない。

## 中身

| パス | 役割 |
| --- | --- |
| `CLAUDE.md` | nagiyu-platform を見るよう案内し、リポジトリ固有のことを書く |
| `.github/pull_request_template.md` | どのリポジトリにも当てはまる共通の PR テンプレート。派生先で育てる |
| `CODEOWNERS` | 既定のレビュアー |
| `MIT_LICENSE`・`Apache_LICENSE` | ライセンス (下記) |

## 作った直後にやること

### GitHub の設定

- Settings → General
  - Default branch を `develop` にする
  - Pull Requests → Automatically delete head branches を ON にする
- Settings → Rules → Rulesets で、ブランチの保護を設定する
- GitHub Actions を使う場合は、Settings → Actions → General → Workflow permissions を、使う workflow に合わせて設定する

### ファイル

- `README.md` を、そのリポジトリの説明に書き換える
- `CLAUDE.md` の「このリポジトリ固有のこと」を埋める
- `CODEOWNERS` を見直す
- 必要に応じて、`.github/pull_request_template.md` にそのリポジトリ向けの項目を足す

## ブランチとリリース

- 既定のブランチは `develop`。作業ブランチから `develop` へ PR で入れる
- リリースがあるリポジトリは、`develop` から `release/vX.Y.Z` を切って版を上げ、`master` へ PR を出す。`master` に入ったら、版が変わったものをリリースする
- 考え方は nagiyu-platform の [ブランチの規約](https://github.com/nagiyu/nagiyu-platform/blob/develop/docs/platform/rules/branching.md) と同じ

このテンプレート自体は、既定のブランチ (`develop`) から派生先が作られる。`develop` に入った時点で、配られる中身になる。
テンプレートはコピーで配られるので、後から変えても派生先には自動では届かない。届けるときは、取り込みたいリポジトリに Issue を立てる。

## ライセンス

MIT と Apache-2.0 のどちらかを選んで使える (`MIT OR Apache-2.0`)。

- [MIT License](./MIT_LICENSE)
- [Apache License 2.0](./Apache_LICENSE)

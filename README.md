# Organization共通のGitHub既定ファイル

`computerlib` orgの既定ファイルを置くリポ。ここに置いたファイルは、orgのどのリポからも「自前を持っていなければ」既定として使われる（[GitHub公式](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)）。コードは持たない。

- **このリポは公開**。既定が効くには公開である必要がある（privateにすると配られなくなる）。置いたものは誰でも読めるので、顧客名・案件の事情・内部の判断は書かない
- 自前の`.github/`を持つリポはそちらが勝つ。既定に寄せたいなら、各リポの自前を消す

## 置いてあるもの

| ファイル | 効き方 |
|---|---|
| `pull_request_template.md` | orgの全リポでPR作成時に出る雛形。自前の`.github/pull_request_template.md`を持つリポはそちらが勝つ |

## ドキュメント

| 場所 | 内容 |
|---|---|
| handbook `dev/github-flow.md` | PR／CIの運用のSSOT。ここは置き場であって、規約の本文は持たない |

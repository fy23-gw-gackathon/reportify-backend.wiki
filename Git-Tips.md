## 概要

git git の meta meta にするための Tips をまとめました。

## 便利なコマンドリスト

### 作業ブランチに最新の develop の内容を取り込む

```sh
git pull --rebase origin develop
```

`error: cannot pull with rebase: Your index contains uncommitted changes.` とエラーが出た場合は、以下のコマンドを打ちましょう。

それでも動かない場合は知りません。

```sh
git stash
git pull --rebase origin develop
git stash pop
```

### コミット履歴をきれいにする

歴史をきれいにしてから PR を出さないとモテません。

以下のコマンドの具体的な使い方は詳しい人に聞いてください。

```sh
git rebase -i head~{n}
```
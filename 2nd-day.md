目的
----

- Pull requestを体感してもらう

- Gitのブランチ運用を体感する

- 一通りRESTfulなアクションを作成する

- ペアプログラミング(風)な開発を体験する

準備
----
1日目までのAMI(aws-dev-all) -> ami-afdd5dae からインスタンス起動

Githubアカウントをリポジトリのコントリビュータに登録

インスタンスログイン後に今回のリポジトリを取得

```sh
$ rm -rf rails-hands-on
$ ssh-keygen -t rsa
```

作成した公開鍵をGithubの`Account Settings` -> `SSH Keys` -> `Add SSH key`から登録
- あとから分かる名前にしておかないといざ消す時に大変です

``` sh
$ git clone git@github.com:darai2k/rails-hands-on.git
```

ペアの作成
----

隣の人とか

AとBで各作業を交代しながらやる感じで

メモ: 理想は経験者+未経験者

リモートブランチの作成 (A,B)
----

リモートにプッシュするブランチなので本当は何の作業用のブランチかがわかる名前のほうがベター

今回はかぶらなくて誰のブランチかわかればよいので`develop-{名前}`で

`git`はブランチ作成のコストがとても低い(ぽんぽん作ってぽんぽん消せる)のでどんどん使って行きましょう(※マージを忘れず)

``` sh
$ git branch develop-{名前} 1st-day
$ git checkout develop-{名前}
```

リモートブランチのpush (A,B)
----

``` sh
$ git push origin develop-{名前}
```

Aさんドライバー、Bさんナビゲーター
====
作業ブランチの作成 (A)
----

プッシュしないでローカルのみで簡潔するブランチ

``` sh
$ git checkout -b add-new
```

新規投稿作成画面の実装 (A)
----

- https://github.com/darai2k/rails-hands-on/commit/0b9475ece193d03867d0956f2aa99ce0dabc557e
- https://github.com/darai2k/rails-hands-on/commit/f14231d0ffceda12bdb097142cb279e112396921
- https://github.com/darai2k/rails-hands-on/commit/9dcd73e0cd25bce0159288a4f06c76d8748944a3

作業ブランチのマージ (A)
----

``` sh
$ git checokout develop-{名前}
$ git merge add-new
$ git branch -d add-new
```

リポジトリへのpush (A)
----

``` sh
$ git push origin develop-{名前}
```

pull request (A)
----

1. [pull request](https://github.com/darai2k/rails-hands-on/pulls)を開く
2. `head branch`に自分がpushしたブランチを指定する
3. `base branch`はペアのブランチを指定する
4. タイトルに適当なもの(ex. 新規投稿作成画面の実装をしました)を入力する
5. `Send pull request`を押して確定する

コードレビュー (B)
----

1. 自分のチームの[pull request](https://github.com/darai2k/rails-hands-on/pulls)を開く
2. コードレビューをする
 - Files Changedでブランチ同士のdiffがまとめてみれる
3. 気になる点やこうしたらよいという提案があったらコメントを書き込む
  - 問題なさそうなら確認した印に肯定的な絵文字をいれる(ex. :+1:)
4. 全員(or適当な人数)が確認したらマージ


Aさんドライバー、Bさんナビゲーター
====
取り込んだ内容でローカルを更新 (B)
----

``` sh
$ git checkout develop-{名前}
$ git fetch
$ git merge origin/develop-{名前}
```

``` sh
$ git log --graph
```

作業ブランチの作成 (B)
----

プッシュしないでローカルのみで簡潔するブランチ

``` sh
$ git checkout -b add-edit
```

投稿編集画面の実装 (B)
----

- https://github.com/darai2k/rails-hands-on/commit/0a02d337cace47f2736a0c95bb235ba3a9b2866e
- https://github.com/darai2k/rails-hands-on/commit/f575803538c124c6c2ddcf11d08dcb319beefff7
- https://github.com/darai2k/rails-hands-on/commit/58d66d69f06f89f0f986e4658b0cdaeb9788ebb4
- https://github.com/darai2k/rails-hands-on/commit/a05c05af4c7d9a3c35b079a2ca3d341f46e030c0

作業ブランチのマージ (B)
----

``` sh
$ git checokout develop-{名前}
$ git merge add-edit
$ git branch -d add-edit
```

リポジトリへのpush (B)
----

``` sh
$ git push origin develop-{名前}
```

pull request (B)
----

1. [pull request](https://github.com/darai2k/rails-hands-on/pulls)を開く
2. `head branch`に自分がpushしたブランチを指定する
3. `base branch`はペアのブランチを指定する
4. タイトルに適当なもの(ex. 新規投稿作成画面の実装をしました)を入力する
5. `Send pull request`を押して確定する

コードレビュー (A)
----

1. 自分のチームの[pull request](https://github.com/darai2k/rails-hands-on/pulls)を開く
2. コードレビューをする
  - Files Changedでブランチ同士のdiffがまとめてみれる
3. 気になる点やこうしたらよいという提案があったらコメントを書き込む
  - 問題なさそうなら確認した印に肯定的な絵文字をいれる(ex. :+1:)
4. 全員(or適当な人数)が確認したらマージ

削除処理の実装 (A)
----

流れはそのまま

- https://github.com/darai2k/rails-hands-on/commit/c097f970856b3da800a0d5305617c741b74838fb

formのパーシャル化 (B)
----

newとeditで利用しているパーシャルはほぼ同じなので共通化をする

- https://github.com/darai2k/rails-hands-on/commit/9d38e6360f2038090d80c686241e3dd1fc8aaf26

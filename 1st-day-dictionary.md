## Ruby
### gem

PHPでいう`pear`のようなもの。

誰でも登録、公開ができる。

Rubyのライブラリは殆どの場合、`gem`として公開されている。

参考: [Rubygems.org](http://rubygems.org)

### rbenv & ruby-build

複数バージョンのrubyを扱うツール

通常ユーザーのホームディレクトリ以下にインストールして利用する。

`Ruby`はディストリビューションなどによってデフォルトが1.8系だったりするので

`rbenv`や`rvm`を利用して1.9系のものを入れるのが主流になっている。

また、デフォルトだとgemをインストールする際にsudo権限が必要になるため、セキュリティ的にもこれらを利用したほうが安全になる。

`rbenv`だけではバージョンの切り替えしか行わないため、`ruby-build`も合わせて利用することが一般的となっています。

今回のハンズオンでは`rbenv-gemset`も使って、`gemset`の切り替えも行なっています。

`rbenv`のほうが`rvm`と比べてシンプルな構成になっている。

よく使うコマンド
- `rbenv install 1.9.3-p374`
- `rbenv global 1.9.3-p374`
- `rbenv local 1.9.3-p374`

インストール時にはビルドオプションも設定可能(例: Mac+homebrewを利用している場合)

```sh
CONFIGURE_OPTS="--with-readline-dir=/Users/darai/src/homebrew/ --with-openssl-dir=/Users/darai/src/homebrew" rbenv install 1.9.3-p374
```

### bundle と Gemfile

`Gemfile`に利用するライブラリのソース(通常は`:rubygems`)とライブラリを記載することにより、`bundle`コマンドを利用してライブラリの
管理をすることができる。

`bundle install`の際に`--path vendor/bundle`等を指定し、指定のディレクトリにインストールすることにより、グローバルな環境を
汚さずにライブラリを利用することができる。

よく使うコマンド

- `bundle install --path vendor/bundle`
- `bundle exec hoge`
- `bundle update hoge`

### bundle exec

`bundle`コマンドでインストールしたライブラリのコマンドを利用する際に`bundle exec command`と指定することにより、`bundle`で
インストールしたライブラリを利用する。

指定しない場合、`system`の`gem`を探索しにいってしまう。

### Rspec

デファクトスタンダードのテストライブラリ

標準の`minitest`や`testunit`と比べて複雑だが、表現力がとても高い

参考: BDD

### Haml

テンプレートライブラリ

インデントで構造を書き表すため、とてもシンプルにHTMLを記述することができる。

本来はhamlファイルをhtmlへコンバートして使うが、`haml-rails`ライブラリを利用することにより、自動でコンバートしてくれる。


## Rails
### 設定より規約

「規約に従うことにより、開発者の設定の負担を減らす」という概念で、Railsの中でも特に重要なものとして扱われることが多い。

慣れないうちは覚えることが多く、大変に感じるが、慣れてくると設定等の手間が非常に省けます。

例
- テーブル名
- クラス名
- ファイル名

参考:
- [設定より規約 - Wikipedia](http://ja.wikipedia.org/wiki/%E8%A8%AD%E5%AE%9A%E3%82%88%E3%82%8A%E8%A6%8F%E7%B4%84)

### REST

ざっくり説明すると操作対象となるリソースをURLで表し、それに対して「GET」「POST」「DELETE」「PUT」を使って操作を行います。

RESTな設計がされているシステムなどををRESTfulと呼びます。

Railsではルーティングで`:resources posts`などと定義すると自動でRESTなルーティングを定義してくれます。

参考:
- [Rails Routing from the Outside In](http://guides.rubyonrails.org/routing.html)
- [REST - Wikipedia](http://ja.wikipedia.org/wiki/REST)

### ジェネレーター

`rails generate`コマンド

対象のコントローラーやモデルだけでなく、`spec`や`view`、マイグレーションファイル等も作成してくれるため、非常に便利です。

### Rake

ビルドツール

Railsでは`migration`やテストを流す時など度々お世話になります。

また、タスクを自作することもできます。

よく使うコマンド
- rake -T
- rake db:migrate
- rake spec

## Git
### Gitとは

分散型バージョン管理システム

`Github`の流行もあり、分散型の中でもメジャー

同様のものに`Mercurial`や`Bazaar`などがある

### Gitの基本の流れ

Subversion

```
Local =(commit)=> Remote Repository
```

Git

```
Local =(add)=> Local(Stage) =(commit)=> Local Repository =(push)=> Remote Repository
```

### .gitignore

svn:ignoreみたいな

`.gitignore`以下にパスを記述することにより、対象のファイル/ディレクトリをバージョン管理に含まれていない場合、明示的にパス
を指定して`git add`をしない限り、コミットされなくなります。

既にコミットされている場合は対象外となります。

通常、プロジェクト以下においてありますが、ユーザーごと(`$HOME/.gitignore`など)でも設定することが可能です

例)利用しているエディタ特有のファイルなどはユーザーの設定におくなど

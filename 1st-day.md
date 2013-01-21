## どこまでやるか

PostsController作成

## 目的


- rbenvを理解してもらう
- railsでひな形(not scaffold)の作成をやってみる

## 準備

### 依存ライブラリのインストール

```sh
sudo yum -y update
sudo yum -y groupinstall "Development Tools"
sudo yum -y install zlib zlib-devel libxml2 libxml2-devel libxslt-devel readline readline-devel openssl openssl-devel # このへん入ってれば最低限
sudo yum -y install sqlite-devel postgresql9-devel
```

### rbenvでrubyのインストール

```
git clone git://github.com/sstephenson/rbenv.git ~/.rbenv
git clone git://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
git clone git://github.com/jamis/rbenv-gemset.git ~/.rbenv/plugins/rbenv-gemset
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
echo 'eval "$(rbenv init -)"' >> ~/.bash_profile
exec $SHELL -l
rbenv install 1.9.3-p374
rbenv rehash
rbenv global 1.9.3-p374
```

### ビルドオプションも設定可能(例: Mac+homebrewを利用している場合)

```sh
CONFIGURE_OPTS="--with-readline-dir=/Users/darai/src/homebrew/ --with-openssl-dir=/Users/darai/src/homebrew" rbenv install 1.9.3-p374
```

### Railsのインストール

```
gem install rails
rbenv rehash
rails new rails-hands-on -T --skip-bundle
cd rails-hands-on

### 初期準備
git init
echo '/vendor/bundle' >> .gitignore
echo '.rbenv-gemsets' >> .gitignore
echo '.ruby-version' >> .gitignore
rbenv local 1.9.3-p374
echo 'bundler' > .rbenv-gemsets
gem install bundler

vim Gemfile
+ gem 'haml-rails'
+ gem 'therubyracer'
+ group :development, :test do
+   gem 'rspec-rails'
+ end

bundle install --path vendor/bundle
bundle exec rails generate rspec:install
git add .
git commit -m 'initial commit'
bundle exec rails server
```

## はじめのいっぽ

- 投稿/表示をするためのモデル/コントローラーを作ります

### デフォルトで存在する不必要なファイルを削除します

```sh
git rm public/index.html
git rm app/assets/images/rails.png
git commit -m 'remove defaults files'
```

### Postモデルを作成し、マイグレーションをします

```sh
bundle exec rails generate model post title:string body:text
# *には日付が入ります。説明のため*化してますが、適切なものに読み替えてください。
vim db/migrate/*_create_posts.rb
```

```ruby
def change
  create_table :posts do |t|
    t.string :title, :null => false
    t.text :body, :null => false

    t.timestamps
  end
end
```

```sh
bundle exec rake db:migrate
git add .
git commit -m 'create post model'
```

### ルーティングを修正します

```sh
bundle exec rake routes
vim config/routes.rb
```

```ruby
 RailsHandsOn::Application.routes.draw do
+  resources :posts
 end
```

```sh
bundle exec rake routes
git add config/routes.rb
git commit -m 'add posts routing'
```

### Postsコントローラーを作成しアクションメソッドを作成します

```sh
bundle exec rails generate controller posts
vim app/controllers/posts_controller.rb
```
[app/controllers/posts_controller.rb](https://github.com/darai2k/rails-hands-on/blob/0258c7946ae0fc58b7b437cebb9bb5422af2f912/app/controllers/posts_controller.rb)

```sh
bundle exec rails server #=> localhost:3000/posts
git add .
git commit -m 'add posts controller'
```

### ルートパスを設定します

```sh
vim config/routes.rb
```

```ruby
 RailsHandsOn::Application.routes.draw do
   resources :posts
+  root :to => 'posts#index'
 end
```

```sh
git add .
git commit -m 'add root path routing'
```

### テンプレートの追加

```sh
vim app/views/posts/index.html.haml
```

[app/view/posts/index.html.haml](https://github.com/darai2k/rails-hands-on/blob/9adef8d72251d9627b1cc53fdd03f857bf679c8f/app/views/posts/index.html.haml)

```sh
git add .
git commit -m 'add template posts#index'
```
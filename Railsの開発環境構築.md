以下をターミナルで実行して下さい。

# homebrewをインストール
[参考URL ](https://brew.sh/index_ja.html)
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

# rubyをインストール

## rbenv、ruby-buildをインストール
```
$ brew install rbenv
$ brew install ruby-build
```
* rbenvとは、rubyのバージョンを管理してくれるツールです。
* ruby-buildは```rbenv install```コマンドを提供するrbenvのプラグインです。

## bash_profileに追記
```
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bash_profile
$ echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bash_profile
$ source ~/.bash_profile
```

## rubyをインストール
```
$ rbenv install 2.3.1
$ rbenv global 2.2.3
$ rbenv rehash
$ ruby -v          # 2.3.1となっていればOK
```

## bundlerのインストール
```
$ gem install bundler
```
> RubyGemsは、Ruby言語用のパッケージ管理システムであり、Rubyのプログラムと（"gem" と呼ばれる）ライブラリの配布用標準フォーマットを提供している。
> gemを容易に管理でき、gemを配布するサーバの機能も持つ。
> Wikipedia : RubyGems

#### bundlerとは？
プロジェクト内で使うGemのパッケージ管理ツール。
Bundlerを利用することで，アプリケーション単位でgemを管理できます。

## アプリ作成開始

今回のプロジェクトのディレクトリを作成
```
$ mkdir project_name
```
今作成したディレクトリに移動
```
$ cd project_name
```

Gemfileの作成
```
$ bundle init
```

Gemfileを編集してrailsのgem を追加する。

```
# frozen_string_literal: true

source "https://rubygems.org"

git_source(:github) {|repo_name| "https://github.com/#{repo_name}" }

gem "rails"
```

--path vendor/bundle を指定し、bundler経由でrailsをvendor/bundleディレクトリにインストール。
一度pathを指定すれば、次回以降指定する必要はありません。
これにより、gemをrailsプロジェクト毎に管理できます。


```
$ bundle install --path vendor/bundle
```

Railsアプリケーションを作成
今回は以下のオプションを指定しています。
* turbolinksを使用しない(Rails4.0から採用された、レンダリング高速化のためのgemですが、今回は使いません)
* test-unitを使用しない

※注意 bundle exec を先頭に付けて下さい。
bundle exec をつけてコマンドを実行すると、Bundlerでプロジェクトにインストールされたgemパッケージを使用してコマンドを実行します。bundle exec なしで、 実行すると、システム共通のコマンドが実行されてしまいます。

```
$ bundle exec rails new --skip-turbolinks --skip-test .

Overwrite Gemfile? (enter "h" for help) [Ynaqdh] Y
(Yを入力してエンター) 
```

サーバを起動
```
$ rails s
(sはserverと同義)
```

http://localhost:3000/ にアクセスして下図の画面が出たら成功！
これから機能を追加していきましょう！

![rails](https://camo.qiitausercontent.com/cd4d5118fe59603857f756a1eb81cc64c626b267/68747470733a2f2f71696974612d696d6167652d73746f72652e73332e616d617a6f6e6177732e636f6d2f302f3137323130362f33303430373964642d663338642d653130352d666634662d3261323665376534363066632e706e67)

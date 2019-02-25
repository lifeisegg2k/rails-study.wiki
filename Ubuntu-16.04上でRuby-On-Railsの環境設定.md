## Ubuntuのパッケージの最新化
```
$ sudo apt-get update
```
インストール可能なパッケージの「一覧」を更新する。
実際のパッケージのインストール、アップグレードなどはおこなわない。
```
$ sudo apt-get upgrade
```
インストール済みのパッケージ更新をおこない、新しいバージョンにアップグレードする。
「有効なパッケージ一覧」を元に実行されるので、 apt-get update と組み合わせてつかう必要がある。
```
$ sudo apt-get update && sudo apt-get upgrade
$ sudo apt-get -y install git curl g++ make zlib1g-dev libssl-dev libreadline-dev libyaml-dev libxml2-dev libxslt-dev sqlite3 libsqlite3-dev nodejs
```

## rbenv のインストール
```
$ git clone https://github.com/sstephenson/rbenv.git .rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
$ exec $SHELL
```

## ruby-build のインストール
```
$ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
```

## ruby のインストール
### Rubyの最新バージョンっていくつか確認します。
```
$ rbenv install -list
$ rbenv install 2.5.1
$ rbenv global 2.5.1
```
### rbenvバージョンを確認します。
```
$ rbenv version
2.5.1 (set by /home/vagrant/.rbenv/version)
```
### rubyのパスを確認します。
```
$ which ruby
/home/vagrant/.rbenv/shims/ruby
```
### rubyのバージョンを確認します。
```
$ ruby -v
ruby 2.5.1p57 (2018-03-29 revision 63029) [x86_64-linux]
```

## Bundler のインストール
```
$ gem install bundler --no-document
Successfully installed bundler-2.0.1
1 gem installed
```

## Ruby on Railsのインストール
Bundler でRailsを入れよう
Gemfile
適当にプロジェクト用ディレクトリを作ってRailsを入れていきます。

console
$> mkdir ~/rails-test
$> cd ~/rails-test
$> bundle init
Writing new Gemfile to /home/user01/rails-test/Gemfile
Gemfile とかいうのができました。中身はこんな感じ。(抜粋)

Gemfile
source "https://rubygems.org"
プロジェクトで必要なライブラリがあれば、ここに追記していけばいいわけですね。

今回は rails が必要なので、ここに追記します。

Gemfile
source "https://rubygems.org"
gem 'rails', '~> 5.0'
GemfileからRailsインストールの実行
デフォルトの bundler install であれば、ユーザのディレクトリ
（/home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/ など） にGemがインストールされますが、ここではプロジェクト依存のGemのインストール先をプロジェクト内のディレクトリ（ vendor/bundle ）にしたいと思います。

下記のコマンドでインストール可能です。

console
$> bundle install --path vendor/bundle

# bundler というコマンドもありますが、 bundle と同じようです。でもbundleコマンドのほうがメジャーのようです。
なお、次回以降 --path オプションはつける必要はありません。 .bundle/config ファイルに記憶されます。

.bundle/config
---
BUNDLE_PATH: vendor/bundle
BUNDLE_DISABLE_SHARED_GEMS: true
Rails初期化
いよいよrailsの初期化。初期化中、Gemfileがコンフリクトするので、サブディレクトリ rails-app にセットアップします。

console
$> bundle exec rails new --skip-bundle rails-app
そのまま実行するとrailsのbundleインストールを望まない形で実施する（＝ vendor/bundle 以外にインストールすｙる）ので、 --skip-bundle をつけていますが、別につけなくても構いません。

あらためてRailsの中身をインストールしてあげましょう。

console
$> cd rails-app
$> bundle install --path vendor/bundle
Rails起動
では立ち上げてみましょう。

console
$> bundle exec rails server
/home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler/runtime.rb:89:in `rescue in block (2 levels) in require': There was an error while trying to load the gem 'uglifier'. (Bundler::GemRequireError)
Gem Load Error is: Could not find a JavaScript runtime. See https://github.com/rails/execjs for a list of available runtimes.
Backtrace for gem load error is:
/home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/execjs-2.7.0/lib/execjs/runtimes.rb:58:in `autodetect'
/home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/execjs-2.7.0/lib/execjs.rb:5:in `<module:ExecJS>'
/home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/execjs-2.7.0/lib/execjs.rb:4:in `<top (required)>'
/home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/uglifier-3.0.0/lib/uglifier.rb:5:in `require'
/home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/uglifier-3.0.0/lib/uglifier.rb:5:in `<top (required)>'
/home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler/runtime.rb:86:in `require'
/home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler/runtime.rb:86:in `block (2 levels) in require'
/home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler/runtime.rb:81:in `each'
/home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler/runtime.rb:81:in `block in require'
/home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler/runtime.rb:70:in `each'
/home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler/runtime.rb:70:in `require'
/home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler.rb:102:in `require'
/home/user01/rails-test/rails-app/config/application.rb:7:in `<top (required)>'
/home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/railties-5.0.0/lib/rails/commands/commands_tasks.rb:88:in `require'
/home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/railties-5.0.0/lib/rails/commands/commands_tasks.rb:88:in `block in server'
/home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/railties-5.0.0/lib/rails/commands/commands_tasks.rb:85:in `tap'
/home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/railties-5.0.0/lib/rails/commands/commands_tasks.rb:85:in `server'
/home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/railties-5.0.0/lib/rails/commands/commands_tasks.rb:49:in `run_command!'
/home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/railties-5.0.0/lib/rails/commands.rb:18:in `<top (required)>'
bin/rails:4:in `require'
bin/rails:4:in `<main>'
Bundler Error Backtrace:
        from /home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler/runtime.rb:85:in `block (2 levels) in require'
        from /home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler/runtime.rb:81:in `each'
        from /home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler/runtime.rb:81:in `block in require'
        from /home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler/runtime.rb:70:in `each'
        from /home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler/runtime.rb:70:in `require'
        from /home/user01/.rbenv/versions/2.2.3/lib/ruby/gems/2.2.0/gems/bundler-1.12.5/lib/bundler.rb:102:in `require'
        from /home/user01/rails-test/rails-app/config/application.rb:7:in `<top (required)>'
        from /home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/railties-5.0.0/lib/rails/commands/commands_tasks.rb:88:in `require'
        from /home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/railties-5.0.0/lib/rails/commands/commands_tasks.rb:88:in `block in server'
        from /home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/railties-5.0.0/lib/rails/commands/commands_tasks.rb:85:in `tap'
        from /home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/railties-5.0.0/lib/rails/commands/commands_tasks.rb:85:in `server'
        from /home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/railties-5.0.0/lib/rails/commands/commands_tasks.rb:49:in `run_command!'
        from /home/user01/rails-test/rails-app/vendor/bundle/ruby/2.2.0/gems/railties-5.0.0/lib/rails/commands.rb:18:in `<top (required)>'
        from bin/rails:4:in `require'
        from bin/rails:4:in `<main>'
立ち上がらん！ http://qiita.com/pugiemonn/items/11a2bc8403e5947a8f13 によると、Gemfile内の therubyracer というやつを有効にしてから、

Gemfile
# コメントはずす
gem 'therubyracer', platforms: :ruby
bundle install するとうまくいくようです。

console
$> bundle install
では再び起動！

console
$> bundle exec rails server                                                                                                                                                                          
=> Booting Puma
=> Rails 5.0.0 application starting in development on http://localhost:3000
=> Run `rails server -h` for more startup options
Puma starting in single mode...
* Version 3.6.0 (ruby 2.2.3-p173), codename: Sleepy Sunday Serenity
* Min threads: 5, max threads: 5
* Environment: development
* Listening on tcp://localhost:3000
Use Ctrl-C to stop
http://localhost:3000 に起動しているはずです。
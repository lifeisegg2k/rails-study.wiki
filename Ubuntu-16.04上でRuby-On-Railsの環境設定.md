## Ubuntuのパッケージの最新化
```shell
$ sudo apt-get update
```
インストール可能なパッケージの「一覧」を更新する。
実際のパッケージのインストール、アップグレードなどはおこなわない。
```shell
$ sudo apt-get upgrade
```
インストール済みのパッケージ更新をおこない、新しいバージョンにアップグレードする。
「有効なパッケージ一覧」を元に実行されるので、 apt-get update と組み合わせてつかう必要がある。
```shell
$ sudo apt-get update && sudo apt-get upgrade
$ sudo apt-get -y install git curl g++ make zlib1g-dev libssl-dev libreadline-dev libyaml-dev libxml2-dev libxslt-dev sqlite3 libsqlite3-dev nodejs
```

## rbenv のインストール
```shell
$ git clone https://github.com/sstephenson/rbenv.git .rbenv
$ echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
$ echo 'eval "$(rbenv init -)"' >> ~/.bashrc
$ exec $SHELL
```

## ruby-build のインストール
```shell
$ git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
```

## ruby のインストール
### Rubyの最新バージョンっていくつか確認します。
```shell
$ rbenv install -list
$ rbenv install 2.5.1
$ rbenv global 2.5.1
```
### rbenvバージョンを確認します。
```shell
$ rbenv version
2.5.1 (set by /home/vagrant/.rbenv/version)
```
### rubyのパスを確認します。
```shell
$ which ruby
/home/vagrant/.rbenv/shims/ruby
```
### rubyのバージョンを確認します。
```shell
$ ruby -v
ruby 2.5.1p57 (2018-03-29 revision 63029) [x86_64-linux]
```

## Bundler のインストール
```shell
$ gem install bundler --no-document
Successfully installed bundler-2.0.1
1 gem installed
```
## 作業用Directory作成
```shell
$ mkdir rails-study
$ cd rails-study
$ bundle init
Writing new Gemfile to /path/to/project_name/Gemfile
```

## Gemfile 修正
```diff
- gem "rails"
+ gem 'rails', '~> 5.2.1'
```

## Ruby on Railsのインストール

```shell
# rails insatll
$ bundle install --path vendor/bundle

# rails project new
$ bundle exec rails new . -B --skip-turbolinks --skip-test
       exist
      create  README.md
      create  Rakefile
      create  .ruby-version
      create  config.ru
      create  .gitignore
    conflict  Gemfile
Overwrite /home/vagrant/rails-study/Gemfile? (enter "h" for help) [Ynaqdhm] y
       force  Gemfile
         run  git init from "."
Initialized empty Git repository in /home/vagrant/rails-study/.git/
...
      remove  config/initializers/cors.rb
      remove  config/initializers/new_framework_defaults_5_2.rb
vagrant@ubuntu-xenial:~/rails-study$
```

### rails 実行
```shell
# defaultで、
$ rails server
=> Booting Puma
=> Rails 5.2.2 application starting in development
=> Run `rails server -h` for more startup options
Puma starting in single mode...
* Version 3.12.0 (ruby 2.5.1-p57), codename: Llamas in Pajamas
* Min threads: 5, max threads: 5
* Environment: development
* Listening on tcp://0.0.0.0:3000
Use Ctrl-C to stop
^C- Gracefully stopping, waiting for requests to finish
=== puma shutdown: 2019-02-25 13:49:55 +0000 ===
- Goodbye!
Exiting

# vagrantの設定でポートを8080を設定したので
$ rails server -b 0.0.0.0 -p 8080

# Windows(ubuntu)の場合は defaultで
$ bundle exec rails server
```
ブラウザで確認しましょう
[確認](http://192.168.33.10:8080/)
SqliteのGemのVersionが合わなくエラー発生するので、Gemfileを修正しないと
```diff
- gem 'sqlite3'
+ gem 'sqlite3', '~> 1.3.6'
```

```shell
# もう一度
$ bundle install
# rails server run
$ rails server -b 0.0.0.0 -p 8080
=> Booting Puma
=> Rails 5.2.2 application starting in development
=> Run `rails server -h` for more startup options
Puma starting in single mode...
* Version 3.12.0 (ruby 2.5.1-p57), codename: Llamas in Pajamas
* Min threads: 5, max threads: 5
* Environment: development
* Listening on tcp://0.0.0.0:8080
Use Ctrl-C to stop
Started GET "/" for 192.168.33.1 at 2019-02-25 13:54:28 +0000
Cannot render console from 192.168.33.1! Allowed networks: 127.0.0.1, ::1, 127.0.0.0/127.255.255.255
Processing by Rails::WelcomeController#index as HTML
```
ブラウザで確認しましょう
- Mac : [確認](http://192.168.33.10:8080/)
- Windows(Ubuntu) : [確認](http://localhost:3000/)
↓vagrantから実行の場合
![rails server run](https://user-images.githubusercontent.com/18433640/53342927-7edc9e80-3952-11e9-95f6-7a87c692e847.png)

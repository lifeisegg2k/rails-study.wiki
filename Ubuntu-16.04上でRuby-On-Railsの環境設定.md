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
/home/admin01/.rbenv/shims/ruby
admin01@ruby-on-rails:~/.rbenv/plugins$
```
### rubyのバージョンを確認します。
```
$ ruby -v
ruby 2.4.1p111 (2017-03-22 revision 58053) [x86_64-linux]
```

## Ruby on Railsのインストール
```
$ gem install rails --version="~> 5.2.1"
$ rbenv rehash
```
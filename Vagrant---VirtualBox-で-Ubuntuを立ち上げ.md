## Vagrantのインストール
[Vagrant by HashiCorp](https://www.vagrantup.com/)からインストーラーがダウンロードできます。
自分のOSに合わせて選択してください。

## VirtualBoxのインストール
[Oracle VM VirtualBox](https://www.virtualbox.org/)からインストーラーがダウンロードできます。
自分のOSに合わせて選択してください。

## Ubuntu環境の初期化
WindowsはDOSプロンプトを起動し、MacはTerminaを起動してubuntu16というディレクトリを作ります。
```
　C:\vagrant\ubuntu16  # Windows
  ~/vagrant/ubuntu16   # Mac/Linux
```

## Vagrantで使用するOSをダウンロードと初期化
「box」という形でOSが公開されているので以下のコマンドでダウンロードする。
種類は[Vagrantbox.es](http://www.vagrantbox.es/)で確認できます。
```
# OSをダウンロード
$ vagrant box add {自分でつけたbox名} {vagrantboxのURL} 
# 初期化
$ vagrant init  {自分でつけたbox名 | vagrantboxのURL} 
```

### Windows
```
C:\vagrant\ubuntu16> vagrant box add ubuntu16 https://cloud-images.ubuntu.com/xenial/current/xenial-server-cloudimg-amd64-vagrant.box
C:\vagrant\ubuntu16> vagrant init ubuntu16    
```

### Mac/Linux
```
~/vagrant/ubuntu16$ vagrant box add ubuntu16 https://cloud-images.ubuntu.com/xenial/current/xenial-server-cloudimg-amd64-vagrant.box
~/vagrant/ubuntu16$ vagrant init ubuntu16     
```

## Vagrantの設定ファイルの変更
Vagrantで使用するOSをダウンロードと初期化が終わると`Vagrantfile`が生成されてます。
このファイルを修正します。
```
$ vi Vagrantfile
```

```
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu16"

  # ローカルへのポート3000アクセスをvmのポート3000に転送（Web開発で必要な場合）
  config.vm.network "forwarded_port", guest: 3000, host: 3000

  # Windowsローカル環境から、192.168.33.10で接続
  config.vm.network "private_network", ip: "192.168.33.10"

  config.vm.provider "virtualbox" do |vb|
    vb.gui = false
    vb.memory = "2048" # メモリは2GB

    vb.customize [
      "modifyvm", :id,
      "--vram", "256", # ビデオメモリ確保（フルスクリーンモードにするため）
      "--clipboard", "bidirectional", # クリップボードの共有
      "--draganddrop", "bidirectional", # ドラッグアンドドロップ可能に
      "--cpus", "2", # CPUは2つ
      "--ioapic", "on" # I/O APICを有効化
    ]
  end
end
```

## 仮想サーバーの立ち上げ
ここでサーバーが立ち上がります。
```
C:\vagrant\ubuntu16> vagrant up  # Windows
~/vagrant/ubuntu16$ vagrant up   # Mac/Linux
```

### 仮想サーバーの確認
```
C:\vagrant\ubuntu16> vagrant status  # Windows
~/vagrant/ubuntu16$ vagrant status   # Max/Linux
Current machine states:

default                   running (virtualbox)
```
runningになっていたらOK！

## 仮想サーバーにログインする
```
C:\vagrant\ubuntu16> vagrant ssh  # Windows
~/vagrant/ubuntu16$ vagrant ssh   # Max/Linux
```
これで、あとは好き放題すればいいわけですね！！

## 仮想サーバーからログアウトする
```
C:\vagrant\ubuntu16> exit  # Windows
~/vagrant/ubuntu16$ exit   # Max/Linux
```

## 仮想サーバーの停止
```
C:\vagrant\ubuntu16> vagrant halt  # Windows
~/vagrant/ubuntu16$ 
```

## 仮想サーバーの削除
構築したサーバーを削除するだけでBoxは削除されません。
```
$ vagrant destroy
```

## Boxの削除
```
vagrant box remove {box名}
```

```
C:\vagrant\ubuntu16> vagrant box remove ubuntu16  # Windows
~/vagrant/ubuntu16$ vagrant box remove ubuntu16   # Max/Linux
```
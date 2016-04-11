# VirtualBox導入

## VirtualBoxダウンロード

https://www.virtualbox.org/wiki/Downloads

`VirtualBox 5.0.16 for OS X hosts  amd64`を選択

# Vagrant導入

## Vagrantダウンロード

https://www.vagrantup.com/downloads.html

## Vagrantインストール

特に注意事項はなし。
インストール完了後、ターミナルを開いてバージョン確認

```
$ vagrant -v
Vagrant 1.8.1
```

## 参考サイト

http://weblabo.oscasierra.net/install-vagrant-onto-macosx/

## Vagrant Pluginのインストール

```
$ vagrant plugin install vagrant-omnibus
$ vagrant plugin install vagrant-aws
$ vagrant plugin install vagrant-chef-zero
$ vagrant plugin install vagrant-vbox-snapshot
```

## Vagrant Pluginの確認

```
$ vagrant plugin list
vagrant-aws (0.7.0)
vagrant-omnibus (1.4.1)
vagrant-share (1.1.5, system)
vagrant-vbguest (0.11.0)
```

# 仮想マシンを作成

## 元となるテンプレートファイル(box)を追加

```
$ vagrant box add {name} {url}
$ vagrant box add centOS70 https://f0fff3908f081cb6461b407be80daf97f07ac418.googledrive.com/host/0BwtuV7VyVTSkUG1PM3pCeDJ4dVE/centos7.box
```

CentOS 7.0 64bit版 (CentOS7.0 x86_64 minimal)を追加します。

## boxの確認

```
$ vagrant box list
```

## 仮想マシンの初期化

### 作業用ディレクトリを作成

```
$ mkdir centOS70
$ cd centOS70
```

### テンプレートboxを指定して初期化

```
$ vagrant init centOS70
```

## 仮想マシンの起動・停止

```
# 起動
$ vagrant up
```

### エラー発生

```
$ vagrant up
Failed to mount folders in Linux guest. This is usually because
the "vboxsf" file system is not available. Please verify that
the guest additions are properly installed in the guest and
can work properly. The command attempted was:

mount -t vboxsf -o uid=`id -u vagrant`,gid=`getent group vagrant | cut -d: -f3` vagrant /vagrant
mount -t vboxsf -o uid=`id -u vagrant`,gid=`id -g vagrant` vagrant /vagrant

The error output from the last command was:

/sbin/mount.vboxsf: mounting failed with the error: No such device
```

#### エラー解決方法

`vagrant-vaguest`プラグインをインストールする
http://techblog.clara.jp/2015/01/vagrant-3-centos7-virtual-machine/

```
$ vagrant plugin install vagrant-vaguest
# 再度実行→成功
$ vagrant up
Bringing machine 'default' up with 'virtualbox' provider...
==> default: VirtualBox VM is already running.
```

CentOS7だけで発生するようです(?)

```
# 状態確認
$ vagrant status
# 停止
$ vagrant halt
```

## 仮想マシンに接続

```
$ vagrant ssh
# root権限
$ su -
パスワード: vagrant
```

## Berkshelf導入

`Berkshelf`はChefとcookbookの依存関係を管理するツール

```
$ gem install berkshelf
```

## `Berksfile`ファイルを作成する。

```
$ cat Berksfile
site :opscode

cookbook 'mysql'
```

```
$ vagrant reload --provision
``
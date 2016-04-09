# 前準備

```
$ gem update
```

# VirtualBoxインストール

[https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

VirtualBox 5.0.16 for OS X hosts amd64を選択

# Vagrantのインストール

[http://vagrantup.com/downloads.html](http://vagrantup.com/downloads.html)

```
$ vagrant plugin install vagrant-omnibus
$ vagrant plugin install vagrant-aws
$ vagrant plugin install vagrant-vaguest
```

## Vagarnt Pluginの確認

```
$ vagrant plugin list
```

# Chefインストール

[https://downloads.getchef.com/chef-dk/](https://downloads.getchef.com/chef-dk/)

## knife-soloのインストール

```
$ chef gem install knife-solo
```


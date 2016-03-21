# Composer 導入

## MacにComposerインストール

```
$ curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer
```

## WindowsにComposerインストール

```
> php -r "readfile('https://getcomposer.org/installer');" | php
> move composer.phar C:\xampp\php\composer.phar
> echo @php "%~dp0composer.phar" %*>C:\xampp\php\composer.bat
```

* PHPのパスは適宜変えること

# Composerコマンド一覧

```
# バージョン確認
$ composer --version

# Composer自身のアップデート
$ composer self-update

# Composerアップデート
$ composer update

# Symfonyプロジェクトインストール
$ composer create-project symfony/framework-standard-edition ./ "2.8.*"
```

## 参考資料

- [基本的な使い方](https://kohkimakimoto.github.io/getcomposer.org_doc_jp/doc/01-basic-usage.html)

# Composerインストール時にRate Limitが発生した場合

```
$ composer install
```

Rate Limit で Tokne(hidden): の入力を求められるのでトークンを作成する必要がある。

## GitHubトークン設定画面を開く

https://github.com/settings/tokens

1. `Personal access tokens` > `Generate new token` ボタンクリック
1. `repo`, `gist`, `user`にチェック
1. `Generate token`

```
$ composer config --global github-oauth.github.com <access-token>
```

## 再度、composer installを実行

```
$ composer install
```
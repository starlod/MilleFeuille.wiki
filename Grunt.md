```
$ npm install -g grunt-cli
$ grunt -version
```

# Bootstrapをflexを有効にして再ビルド

1. `_variables.scss` ファイル内の `$enable-flex` 変数を探す
2. `false` から `true`に変更
3. カレントディレクトリを`bootstrap`ディレクトリへ移動
4. `nam install` 依存関係のインストール
5. `grunt dist;`でリビルド
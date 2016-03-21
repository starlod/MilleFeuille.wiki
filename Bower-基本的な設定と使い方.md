# Bowerまとめ

[Bowerまとめ（概要・導入・コマンド一覧）](http://qiita.com/oreo3@github/items/eb790fc091aa28af8d33)

## .bowerrc

```
{
    "directory": "web/assets/vendor/",
    "json": "bower.json"
}
```

## bower.json

Bowerの設定ファイル

```
{
  "name": "MilleFeuille",
  "homepage": "http://www.starlod.net",
  "authors": [
    "yuki <starlod.ggl@gmail.com>"
  ],
  "description": "",
  "main": "web/app.php",
  "moduleType": [
    "node"
  ],
  "license": "MIT",
  "ignore": [
    "**/.*",
    "node_modules",
    "bower_components",
    "test",
    "tests"
  ],
  "dependencies": {
    "bootstrap": "^3.3.6",
    "jquery": "1.12.0",
    "jquery-migrate": "https://code.jquery.com/jquery-migrate-1.3.0.js",
    "jquery-ui": "^1.11.4",
    "font-awesome": "^4.5.0"
  }
}
```
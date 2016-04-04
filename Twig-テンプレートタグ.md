# テンプレートの基本

## 構文

- `{{ ... }}`: “出力する”: 変数や式の結果をテンプレートに表示する
- `{% ... %}`: “処理する”: テンプレートのロジックを制御するタグで、for ループなどの命令の実行に使用する

### フィルター

Twig にはフィルターという機能もあります。フィルターを使うと、レンダリングされる前にコンテンツを修飾することができます。

```
{{ title|upper }}
```

上記の例ではフィルターを使って変数`title`の内容をすべて大文字に変換して出力します。

## コメントの書き方

```
{# これはコメントです #}
```

# ピックアップ

よく使う構文まとめ

## for



# 参考リンク

- [テンプレートデザイナのためのTwig](https://github.com/symfony-japan/twig-docs-ja/blob/master/templates.rst)
- [タグの種類](http://twig.sensiolabs.org/doc/tags/index.html)
- [フィルタの種類](http://twig.sensiolabs.org/doc/filters/index.html)
- [Twig拡張の書き方](http://twig.sensiolabs.org/doc/advanced.html#creating-an-extension)
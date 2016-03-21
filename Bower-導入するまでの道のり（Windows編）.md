# 導入するまでの道のり（Windows編）

[nodistでNode.jsをバージョン管理](http://qiita.com/satoyan419/items/56e0b5f35912b9374305)

1. Nodist導入(Node.js(npm))
2. Bower導入

## Nodist導入(Node.js(npm))

Nodistとは、Node.js(npm)のバージョン管理するツール。
nodistリポジトリのリリースタグからインストーラをダウンロードする。

[https://github.com/marcelklehr/nodist/releases/](https://github.com/marcelklehr/nodist/releases/)

***Latest release*** タグのものを落とす。

```
> nodist -v
0.7.2
```

### nodist依存ファイルのアップデート

```
> nodist update

> node -v
v5.4.1
```

### インストール可能な nodeバージョンの確認

```
> nodist dist
```

### node.jsの最新バージョンのインストール

```
> nodist latest

> node -v
v5.5.0
```

### インストール済のnode.jsのバージョン一覧を表示

```
> nodist ls
```

### npmバージョン確認

```
> npm -v
3.5.2
```

### npm最新バージョンにアップデート

```
>npm update -g npm

>npm -v
3.6.0
```

## Bowerのインストール

```
> npm install -g bower

> bower -v
1.7.2
```

# リンク

- [ROOT](http://localhost:8080)
- [SwaggerUI](http://localhost:8080/swaggerui/)
- [PHPMyAdmin](http://localhost:8000/)

# 環境構築

```console
$ make mac-install
or 
$ make win-install
```

direnvがないとうまく実行出来ません
[いまさら direnv の解説 - Qiita](https://qiita.com/ngyuki/items/fda1bbf29384bef7a805)

```console
$ direnv allow                                                                                                                                                
direnv: loading .envrc                                                                                                                                                          
direnv: export ~GOPATH
```

上記のようになったら成功です。

# 実行

フロント開発する際は、サーバー単体実行して、APIとして使うことを想定している。
サーバーのレンダリングするのは、distにまとめたプロダクションコードなので、clientフォルダの中身とは同期が取れていない。

## サーバー実行

```console
$ make config-set // 必要な設定ファイルをコピーする token系はslackにて共有してるので、そのままでは使えません
$ make docker-server
```

## フロントもレンダリングする

```
$ make config-set
$ make client-build
$ make docker-server
```

- [ROOT](http://localhost:8080)
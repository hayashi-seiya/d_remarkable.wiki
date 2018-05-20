# LocalSetup

## 開発環境構築
### 事前準備
- [Dockerが動く環境](https://docs.docker.com/docker-for-mac/)
  - ローカルマシン内に仮想環境を構築する

### clone

```
$ git clone git@github.com:hayashi-seiya/d_remarkable.git
```

### 一括セットアップコマンドを実行

```
$ ./docker/bootstrap
```

## 開発
### コンテナサーバ起動

```
$ docker-compose up
```
ブラウザで http://localhost:3000 にアクセスするとRailsアプリケーションが確認できます

### Railsコンソール起動
```
$ docker-compose run --rm app bundle exec rails c

別タブでdocker-compose upしてる状態であれば
$ docker-compose exec app bundle exec rails c
```

### 自動テスト
Guardによるファイル監視を実行

別タブで以下を実行するとファイル変更時に自動テストが実行されます。

rubocopの自動コード修正も合わせて実行されます。

```
$ docker-compose exec app bundle exec guard --force-polling
```
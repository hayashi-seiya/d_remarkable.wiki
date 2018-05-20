# LocalSetup

## 開発環境構築
### 事前準備するもの
- [Dockerが動く環境](https://docs.docker.com/docker-for-mac/install/)
  - ローカルマシン内に仮想環境を構築する

#### docker
上記リンクから、dockerをインストールしてください。  
インストール後、以下コマンドでエラーがでなければ問題ないです。  
(versionは以下に記載しているものと違くても問題ありません)
```
$ docker --version
Docker version 18.03, build c97c6d6

$ docker-compose --version
docker-compose version 1.21.2, build 8dd22a9

$ docker-machine --version
docker-machine version 0.14.0, build 9ba6da9
```

### clone

```
$ git clone git@github.com:hayashi-seiya/d_remarkable.git
```

### 開発環境で使用する環境変数ファイルの用意
```
$ cp .envrc.dist .envrc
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
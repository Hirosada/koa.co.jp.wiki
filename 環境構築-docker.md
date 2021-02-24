# 1,任意のディレクトリを作成

## 2,下記コマンドを実行
　mkdir docker_dir && cd docker_dir
　git clone https://github.com/laradock/laradock.git
　cd laradock
　cp env-example .env

### 3.envファイルの下記を修正
　DATA_PATH_HOST=~/.laradock/data
　# ↓ 以下に編集
　DATA_PATH_HOST=~/.laradock-koa.co.jp/data

### 4,コンテナのビルド
　docker-compose build workspace mysql apache2 nginx php-fpm

### 5、コンテナの起動
　docker-compose up -d workspace apache2 mysq
  docker-compose up -d workspace apache2

### ６、コンテナ内に入る
　docker-compose exec サービス名 bash
※サービス名はdocker-compose statusで確認
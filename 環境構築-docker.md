# 1,任意のディレクトリを作成

# 2,下記コマンドを実行
　mkdir docker_dir && cd docker_dir<br>
　git clone https://github.com/laradock/laradock.git<br>
　cd laradock<br>
　cp env-example .env<br>

# 3.envファイルの下記を修正
　DATA_PATH_HOST=~/.laradock/data<br>
　# ↓ 以下に編集<br>
　DATA_PATH_HOST=~/.laradock-koa.co.jp/data<br>

# 4,コンテナのビルド
　docker-compose build workspace mysql apache2 nginx php-fpm<br>

# 5、コンテナの起動
　docker-compose up -d workspace apache2 mysql<br>
  docker-compose up -d workspace apache2<br>

# ６、コンテナ内に入る
　docker-compose exec サービス名 bash<br>
※サービス名はdocker-compose statusで確認<br>
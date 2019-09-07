## 前提条件

導入における前提条件を提示します.

- git導入済み
- docker, docker-compose コマンドが使用可能

## 開発環境のセットアップ

1. プロジェクトのダウンロード
```bash
git clone https://github.com/bean1310/RaspiMonitor.git
cd RaspiMonitor
```

2. .envファイルの生成
```bash
cp .env.example .env
```
もし, 80, 2222, 3306番ポートを使用しているのであれば, .envファイル内を編集してください.
デフォルトでは
- 80番ポート: nginx
- 2222番ポート: アプリケーション
- 3306番ポート: mariadb

がそれぞれ使用します.


2. コンテナの起動
```bash
docker-compose up -d
```

3. composer/npmのモジュールのダウンロード, マイグレーション
```bash
docker exec -it raspiMonitor_app bash
```
----- ここから RaspiMonitor_appコンテナ内 -----
```bash
cd /var/www/RaspiMonitor/
composer install
npm install
php artisan migrate
```

## sshについて

### 注意
2222番ポートはsshのためにExposeしています.  
通常`docker exec -it raspiMonitor_app bash`でコンテナのbashが使用できます.  
しかし, この方法ではRaspiMonitorで使用するwallコマンドのメッセージが表示されません.  
ssh接続であれば, wallコマンドのメッセージが表示されるため, wallコマンドの結果が必要である場合のみssh接続をしてください.

### sshを利用する手順

```bash
docker exec -it raspiMonitor_app bash
apt install vim
vim /etc/ssh/sshd_config
```

**変更する場所**
- `#PermitRootLogin prohibit-password` -> `PermitRootLogin yes`

```bash
service ssh restart
```
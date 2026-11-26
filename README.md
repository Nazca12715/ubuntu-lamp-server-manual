# Ubuntu Server (LAMP / Apache / WordPress) Setup & Hardening Runbook

Ubuntu Server 仮想マシンの初期構築から、SSHセキュリティ強化、Apacheバーチャルホスト・Basic認証、LAMPスタックによるWordPress運用、Linuxユーザー管理までを再現可能な手順書としてまとめたインフラ構築リポジトリです。

大学（東京工科大学 コンピュータサイエンス学部）のプロジェクト演習Bにて作成し、<a href="https://github.com/Nazca12715/ProEnA_DiscordDialogueBot/">他2本のレポート</a>とあわせて**学部長賞**を受賞しました。講義におけるWindows（WSL）前提の演習環境を、**Apple Silicon Mac（UTM）＋ネイティブSSH/SCP**で完結させるための差分検証も含めています。

A reproducible infrastructure runbook covering Ubuntu Server VM provisioning, SSH hardening, Apache virtual hosts & Basic Auth, LAMP/WordPress deployment, Linux user administration, and macOS/UTM workflow adaptations.

---

## 構成・対象範囲 / Scope

* **OS / Virtualization:** Ubuntu Server (VMware / VirtualBox / UTM on Apple Silicon)
* **Security & Access:** OpenSSH (RSA 4096-bit key auth, password auth disabled, custom port, firewall/port forwarding)
* **Web Server:** Apache2 (Virtual Hosts, `userdir`, Basic Auth via `.htaccess`)
* **Web Application Stack:** LAMP (`Linux`, `Apache`, `MySQL`, `PHP`) + WordPress
* **Operations:** Linux user & `sudo` group provisioning, secure file transfer via `scp`

---

## 1. Ubuntu Server 初期設定 / Initial VM Setup

OSインストール時に **OpenSSH Server** を有効化し、再起動前にインストールメディア（ISO）を取り外します。起動後、パッケージ更新と日本語ロケール・タイムゾーンを設定します。

```bash
# パッケージの更新・アップグレード
sudo apt update
sudo apt upgrade -y

# 日本語環境・タイムゾーン（Asia/Tokyo）・日本語マニュアルの導入
sudo apt install language-pack-ja manpages-ja manpages-ja-dev -y
sudo update-locale LANG=ja_JP.UTF8
sudo dpkg-reconfigure tzdata
```

---

## 2. ネットワーク設定とSSH堅牢化 / Network & SSH Hardening

### 2.1 Firewall / Port Forwarding
外部からVMへアクセスするため、必要なポートのみを開放・転送します。

| Service | Public Port | Private Port | Protocol |
| :--- | :--- | :--- | :--- |
| SSH | `22` (変更後は任意ポート) | `22` | TCP |
| HTTP | `80` | `80` | TCP |

### 2.2 公開鍵認証の導入
ローカルPC側で4096bitのRSA鍵ペアを生成し、VMへ転送します。

```bash
# ローカルPCで鍵ペアを生成
ssh-keygen -t rsa -b 4096 -f ~/.ssh/id_rsa_server

# 公開鍵をVMの ~/.ssh/authorized_keys に登録
ssh-copy-id -i ~/.ssh/id_rsa_server.pub <username>@<YOUR_PUBLIC_IP>

# 秘密鍵を指定してSSH接続
ssh -i ~/.ssh/id_rsa_server <username>@<YOUR_PUBLIC_IP>
```

### 2.3 SSH設定の堅牢化（VM側）
`/etc/ssh/sshd_config` を編集し、パスワード認証を無効化・ポート変更を行ったうえでサービスを再起動します。

```bash
sudo vim /etc/ssh/sshd_config
```

```text
# 例: Port 2022 などに変更
PubkeyAuthentication yes
PasswordAuthentication no
```

```bash
sudo systemctl restart sshd
```

---

## 3. Apache Webサーバー構築と機能設定 / Apache Configuration

```bash
sudo apt install apache2 -y
```

### 3.1 バーチャルホスト（1サーバー・複数ドメイン運用）
IP直打ち用（`/var/www/html1`）と、2つのドメイン用（`/var/www/html2`, `/var/www/html3`）にドキュメントルートを分離します。

```bash
sudo mkdir -p /var/www/html1 /var/www/html2 /var/www/html3
```

`/etc/apache2/sites-available/000-default.conf` の `DocumentRoot` を `/var/www/html1` に変更し、新規サイト設定ファイル（`virtual.conf`, `virtual2.conf`）を作成します。

```apache
# /etc/apache2/sites-available/virtual.conf
<VirtualHost *:80>
    ServerName www.example.com
    DocumentRoot /var/www/html2
    ErrorLog ${APACHE_LOG_DIR}/domain1.error.log
    CustomLog ${APACHE_LOG_DIR}/domain1.access.log combined
</VirtualHost>
```

```apache
# /etc/apache2/sites-available/virtual2.conf
<VirtualHost *:80>
    ServerName blog.example.com
    DocumentRoot /var/www/html3
    ErrorLog ${APACHE_LOG_DIR}/domain2.error.log
    CustomLog ${APACHE_LOG_DIR}/domain2.access.log combined
</VirtualHost>
```

```bash
# 設定を有効化してリロード
sudo a2ensite virtual.conf virtual2.conf
sudo systemctl reload apache2
```

### 3.2 ユーザーディレクトリ（`/~username/`）の有効化

```bash
sudo a2enmod userdir
sudo systemctl reload apache2
mkdir -p ~/public_html
echo "My Personal Page" > ~/public_html/index.html
```

### 3.3 Basic認証の設定
Web公開ディレクトリ外にパスワードファイルを配置し、`.htaccess` で対象ディレクトリを保護します。

```bash
sudo apt install apache2-utils -y
mkdir -p ~/authfiles
htpasswd -c ~/authfiles/passwdfile <BASIC_AUTH_USERNAME>

mkdir -p ~/public_html/secret
vim ~/public_html/secret/.htaccess
```

```apache
AuthType Basic
AuthName "Secret Page"
AuthUserFile /home/<username>/authfiles/passwdfile
require valid-user
```

---

## 4. WordPress構築（LAMPスタック）/ LAMP & WordPress Deployment

### 4.1 LAMPインストールとMySQL初期設定

```bash
sudo apt install lamp-server^ -y
sudo mysql -u root -e "ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '<YOUR_ROOT_PASSWORD>';"
sudo mysql_secure_installation
```

### 4.2 WordPress用データベース・専用ユーザー作成

```sql
CREATE DATABASE wordpress;
CREATE USER 'wordpressuser'@'localhost' IDENTIFIED BY '<YOUR_WP_PASSWORD>';
GRANT ALL ON wordpress.* TO 'wordpressuser'@'localhost';
FLUSH PRIVILEGES;
```

### 4.3 WordPress導入とApache連携

```bash
sudo apt install wordpress -y
sudo a2enmod rewrite
sudo ln -s /usr/share/wordpress /var/www/html/wordpress
```

`/etc/wordpress/config-default.php` を作成します。

```php
<?php
define('DB_NAME', 'wordpress');
define('DB_USER', 'wordpressuser');
define('DB_PASSWORD', '<YOUR_WP_PASSWORD>');
define('DB_HOST', 'localhost');
define('WP_CONTENT_DIR', '/usr/share/wordpress/wp-content');
?>
```

`/etc/apache2/sites-available/000-default.conf` の `</VirtualHost>` 直前に以下を追記し、Apacheを再起動します。

```apache
<Directory "/var/www/html/wordpress">
    AllowOverride All
</Directory>
```

```bash
sudo systemctl restart apache2
```

---

## 5. Linuxユーザー管理 / User Administration

複数人での運用を想定し、設定ファイルをバックアップした上でユーザー作成・`sudo`権限付与・公開鍵登録を行います。

```bash
# バックアップ
sudo cp /etc/passwd /etc/passwd.orig
sudo cp /etc/group /etc/group.orig

# ユーザー作成・パスワード設定・管理者権限付与
sudo useradd -m -c "Team Mate" -s /bin/bash teammate
sudo passwd teammate
sudo usermod -aG sudo teammate

# 対象ユーザーの公開鍵登録（クライアント側から実行）
ssh-copy-id -i ~/.ssh/id_rsa_server.pub teammate@<YOUR_PUBLIC_IP>
```

---

## 6. macOS (Apple Silicon / UTM) 環境での運用ノート / macOS Adaptation Notes

* **WSLとの差異:** Windows環境では `ssh` / `scp` 実行にWSLやWinSCPが推奨されますが、macOSはUNIXベースであるため標準ターミナルからネイティブに完結します。
* **セキュアなファイル転送 (`scp`):** 公開鍵認証と同一の鍵・ポートを利用してローカルで作成したHTML/CSSを直接VMへデプロイしました。

```bash
scp -i ~/.ssh/id_rsa_server ~/Desktop/index.html <username>@<YOUR_PUBLIC_IP>:~/public_html/
```

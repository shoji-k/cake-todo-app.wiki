## Composer

install [Composer](https://getcomposer.org/download/)

以下のようなコマンドを上のサイトで見つけて実行する

```
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === '48e3236262b34d30969dca3c37281b3b4bbe3221bda826ac6a9a62d6444cdb0dcd0615698a5cbe587c3f0fe57a54d8f5') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```

## before installing CakePHP

```
sudo yum install -y php56-intl php56-mbstring
```

## install CakePHP

```
php composer.phar create-project --prefer-dist cakephp/app todo
# Set Folder Permissions ? (Default to Y) [Y,n]? Y
```

## start mysql

```
sudo service mysqld start
```

## アーキテクチャ

### docker container の構成

基本的には以下の4つのコンテナが実行される

* mt
* httpd
* db
* memcached

#### mt

* MTが動作するコンテナ
* `up` の場合には CGI （Apache）、 `up-psgi` の場合には starman でMTが動きます。
* `make cpan-install` が実行されるのもこのコンテナです
    * https://github.com/movabletype/mt-dev/wiki/vagrant-mt-dev#cpan-install

#### httpd

* 書き出されたファイルや、 mt-static のコンテンツを返します
* ダイナミックパブリッシングもここで処理します
* 基本的には apache ですが、 DOCKER_HTTPD_IMAGE を指定することで nginx に差し替えることもできます

#### db

* データベースのコンテナです
* 基本的には mysql/mariadb を想定しています
* DOCKER_MYSQL_IMAGE を指定することで、任意のバージョンのmysql/mariadbを起動することができます

#### memcached

* memcachedのコンテナです
* DOCKER_MEMCACHED_IMAGE=busybox のように指定することで、memcachedを無効化（落ちている）状態にすることができます
## perl

`vagrant mt-dev up PERL=5.40` もしくは、resipeで、 `perl: 5.40` のように指定できるバージョン一覧 （alias name列の文字列を指定する）

|alias name|image name|base image|Perl|Default|
|-|-|-|-|:-:|
|5.28|movabletype/test:perl-5.28|debian:buster|5.28.1||
|5.30|movabletype/test:perl-5.30|fedora:32|5.30.3||
|5.32|movabletype/test:perl-5.32|debian:bullseye|5.32.1||
|5.34|movabletype/test:perl-5.34|fedora:35|5.34.1||
|5.36|movabletype/test:perl-5.36|fedora:37|5.36.1||
|5.38|movabletype/test:perl-5.38|fedora:39|*5.38.2*|*|
|5.40|movabletype/test:perl-5.40|fedora:41|5.40.0||

## PHP

`vagrant mt-dev up PHP=8.2` もしくは、resipeで、 `php: 8.2` のように指定できるバージョン一覧 （alias name列の文字列を指定する）

|alias name|image name|base image|PHP|Default|
|-|-|-|-|:-:|
|7.3|movabletype/test:php-7.3|debian:buster|7.3.31||
|7.4|movabletype/test:php-7.4|fedora:32|7.4.19||
|8.0|movabletype/test:php-8.0|fedora:35|8.0.26||
|8.1|movabletype/test:php-8.1|fedora:37|8.1.25||
|8.2|movabletype/test:php-8.2|fedora:39|8.2.14||
|8.3|movabletype/test:php-8.3|fedora:40|*8.3.12*|*|
|8.4|movabletype/test:php-8.4|fedora:42|8.4.8||

## MySQL/MariaDB

`vagrant mt-dev up DB=mariadb:10.5.1` もしくは、resipeで、 `database: mariadb:10.5.1` のように指定できるバージョン一覧 （image name列の文字列を指定する）

utf8mb4 はどのイメージでも利用可能。

|image name|Default|
|-|:-:|
|mariadb:10.5.2||
|mysql:9.1.0||
|mysql:8.0.32|*|
|mysql:5.7.29||

## perl

`vagrant mt-dev up PERL=5.20` もしくは、resipeで、 `perl: 5.20` のように指定できるバージョン一覧 （alias name列の文字列を指定する）

|alias name|image name|base image|Perl|Default|
|-|-|-|-|:-:|
|5.10|movabletype/dev:perl-5.10|centos:6|*5.10.1*||
|5.20|movabletype/dev:perl-5.20|debian:jessie|5.20.2||
|5.28|movabletype/dev:perl-5.28|debian:buster|*5.28.1*|*|
|5.30|movabletype/dev:perl-5.30|fedora:31|5.30.1||

## PHP

`vagrant mt-dev up PHP=5.6` もしくは、resipeで、 `php: 5.6` のように指定できるバージョン一覧 （alias name列の文字列を指定する）

|alias name|image name|base image|PHP|Default|
|-|-|-|-|:-:|
|5.3|movabletype/dev:php-5.3|centos:6|*5.3.3*||
|5.4|movabletype/dev:php-5.4|php:5.4-apache|*5.4.45*||
|5.5|movabletype/dev:php-5.5|php:5.5-apache|*5.5.38*||
|5.6|movabletype/dev:php-5.6|debian:jessie|*5.6.40*||
|7.1|movabletype/dev:php-7.1|php:7.1-apache|*7.1.33*||
|7.2|movabletype/dev:php-7.2|php:7.2-apache|*7.2.28*||
|7.3|movabletype/dev:php-7.3|fedora:31|7.3.15|*|
|7.4|movabletype/dev:php-7.4|php:7.4-apache|*7.4.3*||

## MySQL/MariaDB

`vagrant mt-dev up DB=mariadb:10.5.1` もしくは、resipeで、 `database: mariadb:10.5.1` のように指定できるバージョン一覧 （image name列の文字列を指定する）

utf8mb4 はどのイメージでも利用可能。

|image name|Default|
|-|:-:|
|mariadb:10.5.1||
|mysql:8.0.19||
|mysql:5.7.29|*|
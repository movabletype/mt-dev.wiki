## perl

`vagrant mt-dev up PERL=5.40` もしくは、resipeで、 `perl: 5.40` のように指定できるバージョン一覧 （alias name列の文字列を指定する）

|alias name|image name|base image|Perl|Default|
|-|-|-|-|:-:|
|5.28|movabletype/test:perl-5.28|debian:buster|*5.28.1*||
|5.30|movabletype/test:perl-5.30|fedora:32|5.30.3||
|5.32|movabletype/test:perl-5.32|debian:bullseye|5.32.1||
|5.34|movabletype/test:perl-5.34|fedora:35|5.34.1||
|5.36|movabletype/test:perl-5.36|fedora:37|5.36.1||
|5.38|movabletype/test:perl-5.38|fedora:39|5.38.2||
|5.40|movabletype/test:perl-5.40|fedora:41|5.40.0||

## PHP

`vagrant mt-dev up PHP=5.6` もしくは、resipeで、 `php: 5.6` のように指定できるバージョン一覧 （alias name列の文字列を指定する）

|alias name|image name|base image|PHP|Default|
|-|-|-|-|:-:|
|5.3|movabletype/test:php-5.3|centos:6|*5.3.3*||
|5.6|movabletype/test:php-5.6|debian:jessie|*5.6.40*||
|7.3|movabletype/test:php-7.3|fedora:31|7.3.15|*|
|7.4|movabletype/test:php-7.4|ubuntu:focal|*7.4.3*||

## MySQL/MariaDB

`vagrant mt-dev up DB=mariadb:10.5.1` もしくは、resipeで、 `database: mariadb:10.5.1` のように指定できるバージョン一覧 （image name列の文字列を指定する）

utf8mb4 はどのイメージでも利用可能。

|image name|Default|
|-|:-:|
|mariadb:10.5.1||
|mysql:8.0.19||
|mysql:8.0.24||
|mysql:5.7.29|*|

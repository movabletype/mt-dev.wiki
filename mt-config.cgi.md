## mt-config.cgi

デフォルトでは mt-config.cgi-original が使われ、そのままでも最低限は動作するが、メールの送信をできるようにしたりするためには mt-config.cgi の調整が必要になる。

### 手順

1. mt-config.cgi-original を mt-config.cgi にコピーする（リネームではなくてコピーがおすすめ）
1. `vagrant mt-dev up RECIPE=xxxxx` をやり直す

### 複数の mt-config.cgi を用意いておいて切り替える

* mt-config.cgi-mt6
* mt-config.cgi-mt7

のようなファイルを用意しておいて、以下のように起動することができる。（mt-devのフォルダの直下に置いてください）

```
$ vagrant mt-dev up RECIPE=7.3 MT_CONFIG_CGI=mt-config.cgi-mt7
$ vagrant mt-dev up RECIPE=6.5.4 MT_CONFIG_CGI=mt-config.cgi-mt6
```
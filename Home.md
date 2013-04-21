Notice:

UPS不調＋原因調査のため、停止していました。

原因機材: http://www.omron.co.jp/ese/ups/product/bn100-140xs/bn100-140xs.html bn100 xs

バッテリーの劣化の模様。とりあえず今すぐどうにかできることではないので外します・・・

Welcome to the isokaze wiki!

* ssh 219.121.0.102 10022 

* 一般ユーザがserviceを動かせる、外部に解放されたport 10080から10089まで。10089を含みます。テスト用ということで。継続的な利用は<username>.tonic-water.comからproxy passされるものを各自reverse proxyなりなんなりでお願いします。
  * lingrbotとか設置する場合はここにメモしてね!
  * python27bot 10080 (nori)
  * pipe 10081 (nori)
  * clojure-lingrbot 10082 (raa0121)
  * plusplus-lingrbot 10083 (raa0121)
  * ruby-lingrbot(trunk) 10084 (raa0121)
  * jruby-lingrbot 10085 (ujihisa)
* [ユーザ用subdomain](https://github.com/bgnori/isokaze/wiki/%E3%83%A6%E3%83%BC%E3%82%B6%E7%94%A8subdomain%E3%81%A8proxy-pass%E8%A8%AD%E5%AE%9A)

* users
  * ujihisa (https://twitter.com/ujm)
  * thinca (https://twitter.com/thinca)
  * raa0121 (https://twitter.com/raa0121)
  * uwanosora (https://twitter.com/uwanosora_n)
  * mattn (https://twitter.com/mattn_jp)
  * momonga (https://twitter.com/supermonoga) 5/中に追加予定

* apt-getでinstalledなつもりの物 ..足りなかったらissueにあげてください
  * jdk
  * vim
  * tmux
  * clojure
  * leiningen
  * scala
  * ghc
  * git
  * grooby with [[gradle]]
  * jenkins
  * python-virtualenv
  * graphviz
  * golang (go version go1)

* sourceから入れたモノ
  * [[python3]]
  * [[ruby2.0]]
  * [[mruby]]
  * [[nginx]] (開発バージョン、websocketをサポートしている物)
  * [[Node.js]] 0.10.0
  * [[Sage]] 5.8
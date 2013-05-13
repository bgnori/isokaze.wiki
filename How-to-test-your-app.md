* 一般ユーザがserviceを動かせる、外部に解放されたport 10080から10089まで。10089を含みます。

* 192.168.2.64にbindしましょう
  * <a href="http://www.sinatrarb.com/configuration.html">ruby sinatra</a> なら set: bindとかです

* テスト用ということで。継続的な利用は<username>.tonic-water.comからproxy passされるものを各自reverse proxyなりなんなりでお願いします。
  * python27bot 10080 (nori)
  * pipe 10081 (nori)
  * clojure-lingrbot 10082 (raa0121)
  * plusplus-lingrbot 10083 (raa0121)
  * ruby-lingrbot(trunk) 10084 (raa0121)
  * jruby-lingrbot 10085 (ujihisa)
  * today-bot 10086 (mattn)
  * english-bot 10087 (mattn)
  * rubinius-lingrbot 10088 (ujihisa)
  * redis-lingrbot 10089 (ujihisa)
  * godreader 10090 (mattn)
  * goreman 10091 (mattn)
* 一般ユーザがserviceを動かせる、外部に解放されたport 10080から10089まで。10089を含みます。

* 192.168.2.64にbindしましょう
  * ruby sintra なら set: bindとかです

テスト用ということで。継続的な利用は<username>.tonic-water.comからproxy passされるものを各自reverse proxyなりなんなりでお願いします。
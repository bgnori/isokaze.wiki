* nginxのserver のなかでproxy passします。継続的にサービスを立てる場合は10080~portではなくてこちらをご利用ください。
  * [[reverse proxy]]
* subdomain用意済み (/etc/nginx/sites-enabled/を参照のこと)
  * raa0121.tonic-water.com => http://localhost:11100;
  * thinca.tonic-water.com => http://localhost:11200;
  * ujihisa.tonic-water.com => http://localhost:11300;
  * uwanosora.tonic-water.com => http://localhost:11400;
  * mattn.tonic-water.com => http://localhost:11600;
  * momonga.tonic-water.com => http://localhost:11700;
  * aoisensi.tonic-water.com => http://localhost:11800;
  * sbwhitecap.tonic-water.com => http://localhost:11900;
  * shun.tonic-water.com => http://localhost:12000;
* to do
  * 負荷監視

* memo
  * userが立てているproxyが負荷を大きくする場合は手段を講じる

* 関連項目
 * [[Portの割り当てポリシー]]
 * [issue #2 Domain](https://github.com/bgnori/isokaze/issues/2)
 * [issue #3 port 80 mapping](https://github.com/bgnori/isokaze/issues/3)
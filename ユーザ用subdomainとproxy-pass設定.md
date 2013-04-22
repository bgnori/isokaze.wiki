* nginxのserver のなかでproxy passします。継続的にサービスを立てる場合は10080~portではなくてこちらをご利用ください。
  * [[reverse proxy]]
* subdomain用意済み
  * thica.tonic-water.com
  * raa0121.tonic-water.com
  * ujihisa.tonic-water.com
  * mattn.tonic-water.com
  * uwanosora.tonic-water.com
  * momonga.tonic-water.com (userとしての追加は5月中)

* to do
  * proxy_passを設定する
  * 負荷監視

* memo
  * userが立てているproxyが負荷を大きくする場合は手段を講じる

* 関連項目
 * [issue #2 Domain](https://github.com/bgnori/isokaze/issues/2)
 * [issue #3 port 80 mapping](https://github.com/bgnori/isokaze/issues/3)
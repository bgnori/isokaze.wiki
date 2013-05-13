現状カオスですが、reverse proxyへの移住が進む過程で、各ユーザが必要とするportが増えてくるためその衝突を防ぐためです。

 * 2013/5/11時点での案
   * [11000 + 100*(id - 1000).. 11099 + 100*(id-1000)] を個人に割り当てる
   * 先頭の10個は外からのデータを受け取るためのportにする
   * 現状のnginxの割り当ては最初のportにする。
   * 例 id=1001のらあさんなら11100-1199がわりあたって、11100がnginxからやってくるportになる

意見があればどうぞ!

* 実施(2013/5/13)
  * 計算式
    >>> def portcal(n):
    ...     return 11000+100*(n - 1000), 11099+100*(n-1000)

|ポート      |割り当て| id |
|-----------|-------|
現状カオスですが、reverse proxyへの移住が進む過程で、各ユーザが必要とするportが増えてくるためその衝突を防ぐためです。

 * 2013/5/11時点での案
   * [11000 + 100*(id - 1000).. 11099 + 100*(id-1000)] を個人に割り当てる
   * 先頭の10個は外からのデータを受け取るためのportにする
   * 現状のnginxの割り当ては最初のportにする。
   * 例 id=1001のらあさんなら11100-1199がわりあたって、11100がnginxからやってくるportになる

意見があればどうぞ!

|ポート|担当        |割り当て                  |
|-----|------------|-------------------------|
|11001|raa0121     |raa0121.tonic-water.com  |
|11001|thinca      |thica.tonic-water.com    |
|11001|ujihisa     |ujihisa.tonic-water.com  |
|11001|uwanosora   |uwanosora.tonic-water.com|
|11001|mattn       |mattn.tonic-water.com    |
|11001|supermomonga|momonga.tonic-water.com  |

   * uname, id, port
   * raa0121 1001
   * thinca 1002
   * ujihisa 1003
   * uwanosora 1004
   * mattn 1006
   * momonga 1007
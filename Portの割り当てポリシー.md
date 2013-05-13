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

# ユーザの割り当て

|ID  |ユーザ       |
|----|------------|
|1001|raa0121     |
|1002|thinca      |
|1003|ujihisa     |
|1004|uwanosora   |
|1006|mattn       |
|1007|supermomonga|

# ポートの割り当て

|ポート      |ユーザ       |割り当て                 |
|-----------|------------|-------------------------|
|11100-11199|raa0121     |raa0121.tonic-water.com  |
|11200-11299|thinca      |thica.tonic-water.com    |
|11300-11399|ujihisa     |ujihisa.tonic-water.com  |
|11400-11499|uwanosora   |uwanosora.tonic-water.com|
|11600-11699|mattn       |mattn.tonic-water.com    |
|11700-11799|momonga     |momonga.tonic-water.com  |

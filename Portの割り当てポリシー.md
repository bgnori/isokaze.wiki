現状カオスですが、reverse proxyへの移住が進む過程で、各ユーザが必要とするportが増えてくるためその衝突を防ぐためです。

* 2013/5/11時点での案
     * [11000 + 100*(id - 1000).. 11099 + 100*(id-1000)] を個人に割り当てる
     * 先頭の10個は外からのデータを受け取るためのportにする
     * 現状のnginxの割り当ては最初のportにする。
     * 例 id=1001のらあさんなら11100-1199がわりあたって、11100がnginxからやってくるportになる


意見があればどうぞ!

* 実施(2013/5/13)
    * 計算式 (python)

    def portcal(n):
        return 11000+100*(n - 1000), 11099+100*(n-1000)

* websocketの振り分け
    * httpの次にくるようにする。
    * 例 id=1001のらあさんな11101がnginxからやってくる websocket portになる

<pre>
        location /ws/ {
                proxy_pass        http://localhost:11101;
                proxy_set_header  Host $http_host;
                proxy_set_header  X-Real-IP  $remote_addr;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
        }
</pre>



# ユーザの割り当て

|ID  |ユーザ       |
|----|------------|
|1001|raa0121     |
|1002|thinca      |
|1003|ujihisa     |
|1004|uwanosora   |
|1006|mattn       |
|1007|momonga     |
|1008|aoisensi    |
|1009|sbwhitecap  |

# ポートの割り当て

|ポート     |割り当て                 |ユーザ      |
|-----------|--------------------------|------------|
|11100-11110|raa0121.tonic-water.com   |raa0121     |
|11111-11199|                          |raa0121     |
|11200-11210|thinca.tonic-water.com    |thinca      |
|11211-11299|                          |thinca      |
|11300-11310|ujihisa.tonic-water.com   |ujihisa     |
|11311-11399|                          |ujihisa     |
|11400-11410|uwanosora.tonic-water.com |uwanosora   |
|11411-11499|                          |uwanosora   |
|11600-11610|mattn.tonic-water.com     |mattn       |
|11611-11699|                          |mattn       |
|11700-11710|momonga.tonic-water.com   |momonga     |
|11711-11799|                          |momonga     |
|11800-11810|aoisensi.tonic-water.com  |aoisensi    |
|11811-11899|                          |aoisensi    |
|11900-11910|sbwhitecap.tonic-water.com|sbwhitecap  |
|11911-11999|                          |sbwhitecap  |
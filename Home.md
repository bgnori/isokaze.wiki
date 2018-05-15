# Welcome to the isokaze wiki!

## Notice:
 * 2018/5/15
   * network機材をreplace/configしました
   * golang 1.10.2

 * 2016/11/30
   *CPU fanが壊れたので交換した。

 * 2016/7/4
   * 16.04 ltsにupgradeしました。


     nori@isokaze:~$ uname -a

     Linux isokaze 4.4.0-28-generic #47-Ubuntu SMP Fri Jun 24 10:09:13 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux

     nori@isokaze:~$ cat /etc/lsb-release

     DISTRIB_ID=Ubuntu

     DISTRIB_RELEASE=16.04

     DISTRIB_CODENAME=xenial

     DISTRIB_DESCRIPTION="Ubuntu 16.04 LTS"


 * 2016/4/19
   * dnsの設定を変更しました
   * sbwhitecapさんのアカウントを停止しました。
 * 2016/4/11 @\_tyru\_ さんをuserに追加しました。
   * shunさんのアカウントを停止しました。（ご利用がない、今後のご利用予定もないため）

 * 2015/10/22 14.04にupgrade

    nori@isokaze:~$ cat /etc/lsb-release
    DISTRIB_ID=Ubuntu
    DISTRIB_RELEASE=14.04
    DISTRIB_CODENAME=trusty
    DISTRIB_DESCRIPTION="Ubuntu 14.04.3 LTS"


 * 2015/4/25
   * 清掃完了. 前回電池を交換したのは2012だった. そのうち交換が必要か.
   * nginx を 1.7.12にversion upしました.
 * 2015/4/24, 25
   * メンテナンスのために停止します
     * snap shotの作成
     * host側のkernel update作業
     * hostハードの筐体内の清掃.
 * 2015/2/10
   * [[UnixBench]]を実行しました.
 * 2014/12/11
   * host のkernelをupdate
   * golang 1.4にupdate(/usr/local/go/)
 * 2014/11/18
   * python3を3.4.2にupdate
   * python2を2.7.8にupdate
   * rubyを2.1.5にupdate
   * golangを1.3.3にupdate
 * 2014/11/7
   * videocardを交換し, VMwareを6.0.4に, hostをSL6.6に更新しました.
 * 2014/11/5
   * update中に生じたvideocardの故障のため停止しました
 * 2014/10/23
   * ルータのファームウェアアップデートに伴い止まってました.
 * 2014/9/19
   * golang 1.3.1にupdateしました.
   * nginx 1.7.5 にupdateしました.
 * 2014/6/19
   * golang 1.3を入れました. /usr/local/goにあります.



## How to:

* ssh 219.121.0.102 10022 
* 利用にあたって
  * 商用利用はできません。(VMwareのライセンス上の制限)
  * Diskは節約してください、というかデータをおくな。何の保証無しだし、容量も少ないです。だいたいDropboxとかあるでしょ？　
  * あえて書くほどのことでもないと思いますが
      * 違法（日本国に限らない）なデータを置かないでください

* [[How to test your app]] 
  * lingrbotとか設置する場合はここにメモしてね!

* [ユーザ用subdomain](https://github.com/bgnori/isokaze/wiki/%E3%83%A6%E3%83%BC%E3%82%B6%E7%94%A8subdomain%E3%81%A8proxy-pass%E8%A8%AD%E5%AE%9A)
   * [[userscript]]

## users
  * アカウント停止中 ujihisa (https://twitter.com/ujm)
  * thinca (https://twitter.com/thinca)
  * raa0121 (https://twitter.com/raa0121)
  * アカウント停止中 uwanosora (https://twitter.com/uwanosora_n)
  * mattn (https://twitter.com/mattn_jp)
  * アカウント停止中 momonga (https://twitter.com/supermomonga)
  * aoisensi (https://twitter.com/aoisensi)
  * sbwhitecap (https://twitter.com/sbwhitecap)
  * アカウント停止中 shun (https://twitter.com/s_of_p)
  * tyru (https://twitter.com/_tyru_)

## apt-getでinstalledなつもりの物 
  * [RabbitMQ](http://www.rabbitmq.com/)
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
  * nkf

## binaryを入れた物
  * [[PhantomJS]] 1.9.0 with PyPhantomJS

## sourceから入れたモノ
  * [[python3]]
  * [[ruby2.0]]
  * [[mruby]]
  * [[nginx]] (開発バージョン、websocketをサポートしている物)
  * [[Node.js]] 0.10.0
  * [[Sage]] 5.8
  * [[llvm]] 3.2
  * [[redis]] 2.6.12
  * [[golang]] 1.1

## 過去のNotice
* 2014/6/17 kernelのversion upを行いました. 
* 2014/5/13 HostのKernelをVersion Up, VMware Playerを6.0.2にUp
* 2014/5/9 golangを1.2.2にupdate.
* 2014/4/25 各種Update作業. Kernel等.
* 2014/4/18 問題が生じたときに解決に不都合があると思われるアカウントを停止
* 2014/4/1 kernel updateに伴い再起動.
* 2014/4/1 activityの無いアカウントと問題が生じたときに解決に不都合があると思われるアカウントを停止
* 2014/2/12 Python3をPython3.3.4にしました.
* 2014/3/20 Python3.4をインストールしました
* 2014/3/20 Python2.7.6をインストールしました
* 2013/12/2 golangを1.2にしました. muninが変なこと(tmpにdirを掘りまくる)をすることを確認, 未対策.
* 2013/9/22 12:00 再起動. カーネルアップデート + 本体の清掃
* 2013/9/5 22:00 再起動. 原因不明の負荷増大. uptimerによると20:45ころから機能していなかった模様. ついでにVMwareを6にあげました
* 2013/9/3 22:00 再起動. 原因不明の負荷増大. uptimerによると19:48ころから機能していなかった模様.
* 2013/9/6 <strike>今度の土曜日(9/6)に再起動します. 先週再起動しなかったため</strike>
* 2013/8/29 <strike>今度の土曜日(8/31)に再起動します. kernel updateがあったため.</strike>
* 2013/8/21 [[メンテナンスポリシー]]を検討し始めました. コメントよろしく.
* 2013/8/20 21:00 頃, 再起動しました.  Kernel Update.
* 2013/8/20 s_of_p(shun)さんを追加しました
* 2013/8/12 memcacehed のportを11211から10211に変更しました
* 2013/8/6 10:30 RabbitMQをいれました 
* 2013/8/5 20:35 再起動. 原因不明の負荷増大
* 2013/8/3 18:55 再起動. 原因不明の負荷増大
* 2013/8/3 uwanosoraさんのアカウントをロックしました。(活動がないため)
* 2013/7/27 jenkisとsageを取り除きました。
* 2013/7/26 VMwareのインスタンスを殺しました。原因不明の200%ふたたび
* 2013/7/25 0100~ Hostのkernel update + guest のdisk image full backup
* 2013/7/16 22:30JSTごろVMwareのインスタンスを殺しました。またhost側のupdateを行いました。[[調査委員会]]
* 2013/7/05 22:09JST Python 3.3.2
* 2013/7/04 13:00JST Ruby 2.0.0.p247
* 2013/6/24 23:40JSTごろ、、VMwareのインスタンスを殺して再起動しました。原因不明
* nginxの設定が変更されました。 proxy_set_header Host $http_host;
* 2013/6/16 22:00JST DNS hosting業者を変更しました。古いDNS hostingもまだ使われています。
* 2013/6/15 10:00JSTごろ、VMwareのインスタンスを殺して再起動しました。原因不明
* 2013/6/14 10:40JSTごろ再起動しました (isokaze/ubuntu のkernel update)
* 2013/6/13 10:00JSTごろ再起動しました (host側の kernel update)
* sbwhitecapさんを追加しました。
* 再起動しました　2013-5-23-2216頃
* ruby 2.0.0-p195, Python3.3.1を入れました。
* aoisensiさんを歓迎しましょう!
* go 1.1を入れました
* 2013/5/13 1600-1730で断続的に再起動がありました。
* [[Portの割り当てポリシー]]の変更しました。
* Notice: momongaさんが追加されました。
* [[checkinstallに関連して起きたと思われる問題]]
* 2013/4/25 (JST) 1715-1730に再起動を行いました。
* [[UPS関係]]
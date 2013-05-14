3.3.1を入れた。
<pre>
nori@isokaze:~/work/python/Python-3.3.1$ which python3
/usr/local/bin/python3
nori@isokaze:~/work/python/Python-3.3.1$ python3
Python 3.3.1 (default, May 14 2013, 08:40:50) 
[GCC 4.6.3] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> 
</pre>

3.3.0をソースからbuild。test結果はこれだけが失敗の模様。
<pre>
======================================================================
FAIL: test_urlwithfrag (test.test_urllib2net.OtherNetworkTests)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/home/nori/work/python/Python-3.3.0/Lib/test/test_urllib2net.py", line 165, in test_urlwithfrag
    "http://docs.python.org/glossary.html#glossary")
AssertionError: 'http://docs.python.org/2/glossary.html' != 'http://docs.python.org/glossary.html#glossary'
- http://docs.python.org/2/glossary.html
?                        --
+ http://docs.python.org/glossary.html#glossary
?                                     +++++++++


----------------------------------------------------------------------
</pre>
3/12 http://nginx.org/download/nginx-1.3.14.tar.gz をbuild, install. 未設定

## proxy_pass関係

        location / {
                proxy_pass        http://localhost:<port>$request_uri;
                proxy_set_header  Host $http_host;
                proxy_set_header  X-Real-IP  $remote_addr;
        }

* 参考
  * [Tip: keep the Host header via nginx proxy_pass](http://www.simplicidade.org/notes/archives/2011/02/nginx_proxy_host_header.html)
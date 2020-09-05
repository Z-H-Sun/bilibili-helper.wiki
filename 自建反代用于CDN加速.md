可以在服务器上使用Nginx配置一个反向代理用于模块的CDN加速，配置如下：
```
server {
        listen 80;
        listen [::]:80;

        server_name upos-hz-mirrorakam.akamaized.net;

        location / {
                proxy_pass                  https://upos-hz-mirrorakam.akamaized.net;  # 这里可以也可使用HTTP，也可以直接填一个与服务器连接快的IP
                postpone_output             0;
                proxy_redirect              off;
                proxy_set_header Host       "upos-hz-mirrorakam.akamaized.net" 。;
                proxy_pass_request_headers  on; # 关键，用于跳进度。参考自https://stackoverflow.com/questions/40274669/nginx-proxy-pass-content-range/40298281#40298281
        }
}
```

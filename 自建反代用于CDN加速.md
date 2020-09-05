可以在服务器上使用Nginx配置一个反向代理用于模块的CDN加速，配置如下：
```
server {
        listen 80;    # 可以用其他端口，但记得在自定义CDN一栏填上端口
        listen [::]:80;  # 可有可无，暂不支持IPv6

        server_name upos-hz-mirrorakam.akamaized.net;   # 不可改

        location / {
                proxy_pass                  https://upos-hz-mirrorakam.akamaized.net;  # 这里可以也可使用HTTP，也可以直接填一个与服务器连接快的IP
                postpone_output             0;
                proxy_redirect              off;
                proxy_set_header Host       "upos-hz-mirrorakam.akamaized.net";  # proxy_pass填ip时，不要忘了设置Host
                proxy_pass_request_headers  on; # 关键，用于跳进度。参考自https://stackoverflow.com/questions/40274669/nginx-proxy-pass-content-range/40298281#40298281
        }
}
```

此外，也可以直接端口转发到`upos-hz-mirrorakam.akamaized.net:80`
这里列出一些Nginx常用的配置。

#参考文档
* [nginx documentation](http://nginx.org/en/docs/)

#常用编译参数
~~~shell
./configure --prefix=/opt/nginx --with-http_ssl_module
~~~

#普通server
可以添加一个`server`来供访问静态内容：
~~~nginx
server {
    set $PP_ROOT /opt/root;

    listen 80;
    server_name mydomain.com;

    charset utf-8;
    server_tokens off;

    location / {
        root   $PP_ROOT/web/public;
        index  index.html index.htm;
    }
}
~~~

#gzip
使用gzip来压缩文本文件（`gzip_types`中已经包含了`text/html`，不必重新添加）：
~~~nginx
gzip on;
gzip_types text/javascript application/javascript  text/css;
gzip_comp_level 5;
~~~

`gzip`通常放到`http`、`server`中，也可以放到`location`中。

#post内容尺寸
当需要上传文件或者提交长文本时，可以设定`client_max_body_size`的值：
~~~nginx
client_max_body_size 8M;
~~~

`client_max_body_size`通常放到`http`、`server`中，也可以放到`location`中。

#隐藏版本号
可以使用`server_tokens`来隐藏Nginx的版本号。
~~~nginx
server_tokens off;
~~~

`server_tokens`通常放到`http`中，也可以放到`server`、`location`中。

#设定fastcgi
当需要将特定请求转发到后端的CGI程序处理时，可以加入一个`server`：
~~~nginx
server {
    set $PP_ROOT /opt/root;

    listen 80;
    server_name mydomain.com;

    charset utf-8;
    server_tokens off;

    location / {
        root   $PP_ROOT/web/public;
        index  index.html index.htm;
        try_files $uri @fastcgi;
    }

    location @fastcgi {
        root           $PP_ROOT;
        fastcgi_pass   127.0.0.1:9000;
        fastcgi_index  "";
        fastcgi_param  SCRIPT_FILENAME  $PP_ROOT/web/scripts/dispatch.php;
        fastcgi_hide_header X-Powered-By;
        include        fastcgi_params;
    }
}
~~~

#负载均衡
可以使用`upstream`设置一组负载均衡服务器：
~~~nginx

upstream cp.ppk.servers {
    server 192.168.1.100:8080;
    server 192.168.1.101:8080;
    server 192.168.1.102:8080;
}

server {
    listen 80;
    server_name cp.com *.cp.com;

    server_tokens off;

    location / {
        proxy_hide_header X-Powered-By;
        proxy_set_header PP-HOST $host;
        proxy_pass http://cp.ppk.servers;
    }
}
~~~

#lua支持
## 安装lua-nginx模块
 * 下载https://github.com/openresty/lua-nginx-module/releases
 * yum instlal lua-devel
 * ./configure ... --add-module=/opt/softwares/lua-nginx-module-0.10.2/

这里列出一些Nginx常用的配置。

#gzip
使用gzip来压缩文本文件（`gzip_types`中已经包含了`text/html`）：
~~~
gzip on;
gzip_types text/javascript application/javascript  text/css;
gzip_comp_level 5;
~~~

#post内容尺寸
当需要上传文件或者提交长文本时，可以设定`client_max_body_size`的值：
~~~
client_max_body_size 8M;
~~~

#设定fastcgi
当需要将特定请求转发到后端的CGI程序处理时，可以加入一个`server`：
~~~
server {
    set $PP_ROOT /opt/root;

    listen 80;
    server_name mydomain.com;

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
        include        fastcgi_params;
    }
}
~~~

配置nginx配置  
vi /etc/nginx/conf.d/ooi3.conf  

> server {  

>   listen 80;  

>   server_name 这里写你的域名;  


>   location = /favicon.ico {  

>     alias /srv/ooi3/static/img/favicon.ico;  

>   }  

>   location ^~ /static/ {  

>     alias /srv/ooi3/static/;  

>   }  

>   location ~ /kcs/resources/image/world/(.*)\.png$ {  

>     proxy_connect_timeout 1m;  

>     proxy_read_timeout 1m;  

>     proxy_pass http://127.0.0.1:9999;  

>   }  

>   location /kcs/ {  

>     proxy_pass http://203.104.209.102;  

>   }  

>   location / {  

>     gzip_vary on;  

>     gzip_proxied any;  

>     gzip_types text/html text/plain text/javascript text/css application/javascript;  

>     proxy_set_header Host $http_host;  

>     proxy_set_header X-Real-IP $remote_addr;  

>     proxy_set_header X-Scheme $scheme;  

>     proxy_connect_timeout 1m;  

>     proxy_read_timeout 1m;  

>     proxy_pass http://127.0.0.1:9999;  

>   }  

>   access_log /var/log/nginx/ooi3.access.log;  

>   error_log /var/log/nginx/ooi3.error.log;  

> }  

配置supervisor配置文件  
vi /etc/supervisord.conf  
在底部添加配置  
> [program:ooi3]  

> command=/srv/ooi3/bin/python3.4 /srv/ooi3/ooi.py  

> environment=OOI_SECRET_KEY="这里输入32个大小写英文字母和数字"  

> directory=/srv/ooi3  

> autostart=true  

> autorestart=true  

> user=root  

启动supervisor  
`supervisord -c /etc/supervisord.conf`  

重启nginx  
`/etc/init.d/nginx restart`  
  [2]: http://supervisord.org/installing.html
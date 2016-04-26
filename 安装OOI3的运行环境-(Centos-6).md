测试了很多次，能够在Centos上运行OOI的配置。  

PS：Centos在非必需情况下(服务商仅提供了Centos)不建议使用，需要动手编译的过程很多，建议使用[Ubuntu]  
(https://github.com/acgx/ooi3/wiki/%E9%85%8D%E7%BD%AEOOI3-(Ubuntu-14.04))  

yum update  

yum groupinstall "Development Tools" "Development Libraries"  

yum -y install readline-devel  
yum install python-setuptools && easy_install pip  
安装supervisor
参考[官方文档][2] 安装  
easy_install supervisor   


yum -y install openssl-devel  

cd /opt  

wget https://www.python.org/ftp/python/3.4.3/Python-3.4.3.tgz  

tar xzvf Python-3.4.3.tgz  

cd Python-3.4.3  

./configure --prefix=/opt/python3.4.3  

make && make install  


ooi需要libffi-devel环境，必须要添加第三方源才能安装，官方源安装不上  

创建第三方源文件  

vi /etc/yum.repos.d/rpmforge.repo  

输入  
[rpmforge]  

name = Red Hat Enterprise $releasever - RPMforge.net - dag  

mirrorlist = http://apt.sw.be/redhat/el5/en/mirrors-rpmforge  

enabled = 1  

protect = 0  

gpgkey = file:///etc/pki/rpm-gpg/RPM-GPG-KEY-rpmforge-dag  

gpgcheck = 1  
加载GPG密匙  

sudo rpm --import http://apt.sw.be/RPM-GPG-KEY.dag.txt  

安装libffi-devel  

sudo yum install libffi-devel  


获取ooi3源代码  
yum install git  

cd /srv  

git clone https://github.com/acgx/ooi3.git  

/opt/python3.4.3/bin/pyvenv ooi3  

cd ooi3  


source bin/activate  

pip install -U pip setuptools  

pip install -r requirements.txt  

安装nginx  

参考[安装即可][1]


 
配置nginx配置  
vi /etc/nginx/conf.d/ooi3.conf  

  server {
  listen 80;
  server_name 这里写你的域名;

  location = /favicon.ico {
    alias /srv/ooi3/static/img/favicon.ico;
  }
  location ^~ /static/ {
    alias /srv/ooi3/static/;
  }

  location ~ /kcs/resources/image/world/(.*)\.png$ {
    proxy_connect_timeout 1m;
    proxy_read_timeout 1m;
    proxy_pass http://127.0.0.1:9999;
  }
  location /kcs/ {
    proxy_pass http://203.104.209.102;
  }

  location / {
    gzip_vary on;
    gzip_proxied any;
    gzip_types text/html text/plain text/javascript text/css application/javascript;
    proxy_set_header Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Scheme $scheme;
    proxy_connect_timeout 1m;
    proxy_read_timeout 1m;
    proxy_pass http://127.0.0.1:9999;
  }

  access_log /var/log/nginx/ooi3.access.log;
  error_log /var/log/nginx/ooi3.error.log;
}  

配置supervisor配置文件  
vi /etc/supervisord.conf  
在底部添加配置  
[program:ooi3]  

command=/srv/ooi3/bin/python3.4 /srv/ooi3/ooi.py  

environment=OOI_SECRET_KEY="这里输入32个大小写英文字母和数字"  

directory=/srv/ooi3  

autostart=true  

autorestart=true  

user=root  

启动supervisor  
supervisord -c /etc/supervisord.conf  

重启nginx  
/etc/init.d/nginx restart  

  [1]: https://gist.github.com/ifels/c8cfdfe249e27ffa9ba1
  [2]: http://supervisord.org/installing.html
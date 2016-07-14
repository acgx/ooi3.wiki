with many times test,there config can be run on Centos6/7.

PS：we recommend you use [Ubuntu]  
(https://github.com/acgx/ooi3/wiki/%E9%85%8D%E7%BD%AEOOI3-(Ubuntu-14.04))  

yum update  

yum groupinstall "Development Tools" "Development Libraries"  

yum -y install readline-devel  

yum install python-setuptools && easy_install pip  

yum install supervisor

see[doc][2] install it  

easy_install supervisor   

yum -y install openssl-devel  

cd /opt  

wget https://www.python.org/ftp/python/3.4.3/Python-3.4.3.tgz  

tar xzvf Python-3.4.3.tgz  

cd Python-3.4.3  

./configure --prefix=/opt/python3.4.3  

make && make install  

ooi need libffi-devel,so you need add third-party source,  
[see this link to install libffi-devel](https://gist.github.com/rderoldan1/5920539)  

get ooi3 source code  
yum install git  

cd /srv  

git clone https://github.com/acgx/ooi3.git  

/opt/python3.4.3/bin/pyvenv ooi3  

cd ooi3  


source bin/activate  

pip install -U pip setuptools  

pip install -r requirements.txt  

install nginx  

see [this link to install][1]
 [1]: https://gist.github.com/ifels/c8cfdfe249e27ffa9ba1
 [2]: http://supervisord.org/installing.html

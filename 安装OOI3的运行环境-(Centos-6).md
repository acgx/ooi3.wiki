测试了很多次，能够在Centos上运行OOI的配置，理论支持centos 7。  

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
 [1]: https://gist.github.com/ifels/c8cfdfe249e27ffa9ba1
 [2]: http://supervisord.org/installing.html

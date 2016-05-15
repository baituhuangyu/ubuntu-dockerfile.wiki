Welcome to the ubuntu-dockerfile wiki!

1、安装debootstrap，sudo apt-get install debootstrap  -y

2、使用163的源安装拉取ubuntu

sudo debootstrap --variant=buildd --arch=amd64 trusty trusty http://mirrors.163.com/ubuntu/

3、创建docker img。。。。

4、进入 img。。

5、进入镜像后是root。
   apt-get install vim
   
   apt-get install ping
   
   apt-get install iptables

   apt-get install ufw
   
   apt-get install pppoeconf   

   有人说docker的container需要...
   http://stackoverflow.com/questions/27556328/giving-full-access-to-eth1-to-docker-container

   pppoeconfig



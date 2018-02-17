!!! 这个网络问题很让我恼火,它不好使2次了.简直无法忍受.
## VMVare的设置
把我所有打马赛克的地方改成你所要的数字:比如20

1. 网络连接选择-NET
主要设置vmnet8.虚拟机设置为net模式.我使用的是这种模式.

![](http://upload-images.jianshu.io/upload_images/7505161-65904a19ab976ec2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2. 开始dhcp的设置(不设置也可以)

![](http://upload-images.jianshu.io/upload_images/7505161-41716767be4e9b33.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

3. NET的设置

主要是设置网关

![](http://upload-images.jianshu.io/upload_images/7505161-1b29892facc0ce5a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



其实解决ping外网不通就两步:
### 编辑 vi /etc/resolv.conf
```
nameserver 8.8.8.8
nameserver 8.8.4.4
```
### 编辑 vi /etc/sysconfig/network-scripts/ifcfg-ens33 
```
TYPE=Ethernet
BOOTPROTO=static
DEFROUTE=yes
IPV4_FAILURE_FATAL=yes
IPV6INIT=yes
IPV6_AUTOCONF=yes
IPV6_DEFROUTE=yes
IPV6_FAILURE_FATAL=no
IPV6_ADDR_GEN_MODE=stable-privacy
NAME=ens33
UUID=46f38b56-be63-4a67-b9f5-8002caba1cfa
DEVICE=ens33
ONBOOT=yes  # 必须yes,这是开启网络连接的必选项
IPADDR=192.168.20.133
NETMASK=255.255.255.0
GATEWAY=192.168.20.1
```
## 图形页面设置

之前6.5版本的是`setup`,到了7.2版本变成了`nmtui`

![](http://upload-images.jianshu.io/upload_images/7505161-07b43818beb12602.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![](http://upload-images.jianshu.io/upload_images/7505161-87b9ab6831c4a961.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## ping 不同的问题

先各种ping,在虚拟机上,`ping 127.0.0.1`,`ping 8.8.8.8`,`ping 你设置的静态IP`

win7上`ping 你设置的静态IP`.

都ping 同就好了,如果是主机ping宿主机ping不通,很明显的,下面就可以解决.

如果宿主机ping百度ping不通,那么就是上面的两个配置:`resolv.conf`&&`ifcfg-ens33`有问题.

centos7中重启网络的命令好像有两种:`service network restart` && `systemctl restart network`


设置win7本地网络,我的是笔记本无线网络.所以要设置

![](http://upload-images.jianshu.io/upload_images/7505161-73ed26f2589e7e2e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

输入cmd,进入doc窗口,试试ipconfig,看看是不是你所设置的静态IP,如果不是,follow me:

先瞅瞅是不是你设置的静态IP

![](http://upload-images.jianshu.io/upload_images/7505161-a2015130399954fc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

要不是就改改

![](http://upload-images.jianshu.io/upload_images/7505161-0b3586d95473ca80.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 关闭虚拟机的防火墙

也有点可能性吧.

我记得以前是`chkconfig iptables off`,现在应该是把iptables封装成别的了,7版本都不认识iptables,据说还要安插件它才认识,不过还是算了,我们还是认识新的东西吧.新命令如下:

```
关闭防火墙：
systemctl stop firewalld.service
开启防火墙：
systemctl start firewalld.service
关闭开机启动：
systemctl disable firewalld.service
开启开机启动：
systemctl enable firewalld.service

防火墙等于设置了2层保障
```
同样的问题,我遇到了2次,下次别想坑我,我就按着这个来.反正我搞好了.

## 详细链接
[Centos7配置静态IP以及遇到ping百度不通的解决方式](http://blog.csdn.net/zl570932980/article/details/78260951)
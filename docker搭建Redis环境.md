## 先安装git服务
```
1. 删除旧版本
yum remove git
2. 安装新版本
yum install curl-devel expat-devel gettext-devel openssl-devel zlib-devel gcc perl-ExtUtils-MakeMaker
3.安装git
yum install git
```
4.必然会出现权限不足的情况

权限不足解决方式:就是把私钥放到github/setting/ssh添加id_rsa.pub里面的内容就可以了.

![](http://upload-images.jianshu.io/upload_images/7505161-3a7dc8c731f777b7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

[更加详细的步骤](https://www.cnblogs.com/xsilence/p/6001938.html)

## 安装Redis集群-1主2从

### 拉取网易蜂巢的镜像
```
docker pull hub.c.163.com/library/redis:latest
```
### 启动3个不同端口的Redis容器
```
docker run --name r-6379 -p 6379:6379 -d hub.c.163.com/library/redis
docker run --name r-6380 -p 6380:6379 -d hub.c.163.com/library/redis
docker run --name r-6381 -p 6381:6379 -d hub.c.163.com/library/redis
```
### 3.查看不同端口的Docker容器的内网IP
先用`docker ps` 列出正在运行的容器

然后用下面的命令查容器的内网IP
`docker inspect container_id`
```
1. redis-6379  172.17.0.2
 "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "NetworkID": "a15ddff020158933bfa0e5619ed9deebee0ab8c683bcd0073549de967ca4dcfc",
                    "EndpointID": "a3a178747b20fb9a3a6ea6a7183fff45c5c7a6234e70f03a5c39b43962a3207b",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.2",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "02:42:ac:11:00:02",
                    "DriverOpts": null
                }
            }

2. redis-6380  172.17.0.3 
  
"Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "NetworkID": "a15ddff020158933bfa0e5619ed9deebee0ab8c683bcd0073549de967ca4dcfc",
                    "EndpointID": "16124400ea2ea6c6ba361d6ac7481796251d45fa7c121d05c3340fd76b84d289",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.3",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "02:42:ac:11:00:03",
                    "DriverOpts": null
                }
            }

3. redis-6381   172.17.0.4 

 "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "NetworkID": "a15ddff020158933bfa0e5619ed9deebee0ab8c683bcd0073549de967ca4dcfc",
                    "EndpointID": "e5a981a652230e57b2f8b0c010c7aa31eb1c75c4748c204d0bd2e84bc6183f78",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.4",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "02:42:ac:11:00:04",
                    "DriverOpts": null
                }
            }
```
可以看出三个Redis的内网如下:
```
redis-6379：172.17.0.2:6379
redis-6380：172.17.0.3:6379
redis-6381：172.17.0.4:6379
```
## 3.集群分布
r-6379为主机,其余2为从机.

进入容器内部

`docker exec -ti 83e5db6dd43d /bin/bash`

可以进入Redis的客户端查看集群搭建情况

输入`redis-cli`进入Redis客户端

输入命令查看`info replication`查看集群搭建情况,如下:
![](http://upload-images.jianshu.io/upload_images/7505161-bec5734316157ac1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

可以看出这是我搭建好的情况.

未配置前，三台redis均为 master主机

### 输入命令,配置从机
```
分别在r-6380和r-6381使用 SLAVEOF 172.17.0.2 6379 命令
在r-6379 使用 info replication 命令，验证主从关系是否配置成功
```
## 配置哨兵模式

可行性:基于现有的3台Redis容器服务，互相启动一个Redis哨兵

```
1. 分别进入3台Redis容器内部
2. 使用 docker exec -ti 容器ID /bin/bash 分别进入三个Redis容器
3. 进入根目录,输入cd /
4. 相当于你进入一个新的系统,没有vi & vim服务的支持,所以需要我们更新和安装vim服务,很可怕,三个容器内部都要这么干.
   apt-get update                apt-get install vim –y
5. 编辑 sentinel.conf文件   输入后面的内容   sentinel monitor host6379 172.17.0.2 6379 1
6. 使用 redis-sentinel /sentinel.conf 启动Redis哨兵监控
7. ps -ef | grep redis,可以看到redis-server和redis-sentinel正在运行
```
这是搭建成功的显示

![](http://upload-images.jianshu.io/upload_images/7505161-2b3bcc8a07137678.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 验证方法

docker ps && docker stop imgae_id(可以关闭主机6379的容器) && 进入1380或者6381容器,打开哨兵监控,就可以看到他们之间又选出了一个主机工作.

关闭6379主机做出的测试:

这样就选择出6380作为新的主机工作了.



## 保存镜像

别忘了保存镜像
```
docker commit 容器Name/容器ID

三个都保存一下
比如:
docker commit r-6379
docker commit r-6380
docker commit r-6381
```

## 三主三从的参考
```
docker run --name r-6382 -p 6382:6379 -d hub.c.163.com/library/redis
docker run --name r-6383 -p 6383:6379 -d hub.c.163.com/library/redis
docker run --name r-6384 -p 6384:6379 -d hub.c.163.com/library/redis

内网IP对照:
6379 172.17.0.3
6380 172.17.0.2
6381 172.17.0.4

SLAVEOF 172.17.0.3 6379
sentinel monitor host6379 172.17.0.3 6379 1

6382 172.17.0.5(主)
6383 172.17.0.6(从)
6384 172.17.0.7(从)

进入客户端
分别在6383&6384输入
SLAVEOF 172.17.0.5 6379
sentinel monitor host6379 172.17.0.5 6379 1


docker run --name r-6385 -p 6385:6379 -d hub.c.163.com/library/redis
docker run --name r-6386 -p 6386:6379 -d hub.c.163.com/library/redis
docker run --name r-6387 -p 6387:6379 -d hub.c.163.com/library/redis


内网IP对照:
6385 172.17.0.8
6386 172.17.0.9
6387 172.17.0.10

进入客户端
分别在6383&6384输入
SLAVEOF 172.17.0.8 6379
分别在6385&6386&6387输入
sentinel monitor host6379 172.17.0.8 6379 1
```

## 参考文章
[Centos7下Docker环境下搭建简单的Redis集群](https://segmentfault.com/a/1190000010131816)
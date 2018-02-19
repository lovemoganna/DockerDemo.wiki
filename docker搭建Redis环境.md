## 1.先安装git服务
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

## 2.安装Redis

### 1.拉取网易蜂巢的镜像
```
```
### 2.启动3个不同端口的Redis容器
### 3.查看不同端口的Docker容器的内网IP
`docker inspect container_id`
```
1. redis-6379  172.17.0..2:6379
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

2. redis-6380  172.17.0.3:6380
  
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

3. redis-6381   172.17.0.4:6381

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
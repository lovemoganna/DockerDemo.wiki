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

### 1.使用Dockerfile安装
```
    # "ported" by Adam Miller <maxamillion@fedoraproject.org> from  
    #   https://github.com/fedora-cloud/Fedora-Dockerfiles  
    #  
    # Originally written for Fedora-Dockerfiles by  
    #   Aditya Patawari <adimania@fedoraproject.org>  
      
    FROM centos:centos7  
    MAINTAINER The CentOS Project <cloud-ops@centos.org>  
      
    RUN yum -y update; yum clean all  
    RUN yum -y install epel-release; yum clean all  
    RUN yum -y install redis; yum clean all  
      
    EXPOSE 6379  
      
    # log on stdout instead of writing to file  
    RUN sed -i 's/^\(logfile\s*\).*$/\1""/g' /etc/redis.conf  
      
    # Fix permissions to allow for running on openshift  
    COPY fix-permissions.sh ./  
    RUN ./fix-permissions.sh /var/log/redis/ && \  
        ./fix-permissions.sh /var/lib/redis/  
      
    # By default will run as random user on openshift and the redis user (997)  
    # everywhere else  
    USER 997  
          
    ENTRYPOINT ["redis-server"]  
    CMD ["/etc/redis.conf", "--bind", "0.0.0.0"]  
```
### 2.脚本
```
    <span style="font-size:18px;">#!/bin/sh  
    # Taken from https://raw.githubusercontent.com/openshift/sti-base/master/bin/fix-permissions  
    # Fix permissions on the given directory to allow group read/write of   
    # regular files and execute of directories.  
    chgrp -R 0 $1  
    chmod -R g+rw $1  
    find $1 -type d -exec chmod g+x {} +</span>  
```
### 3.构建Redis镜像
别落下后面那个  .
```
docker build -t centos7/redis:centos7 .
```
### 4.检查镜像

### 5.启动Redis
```
docker run -d -p 6379:6379 centos7/redis:centos7  
```
### 6.创建多实例
```
docker run -d -p 6479:6479 centos7/redis:centos7  
```

### 7.查询容器的pid
```
docker inspect --format "{{ .State.Pid}}" <container-id> 
```

### 8.通过得到的Pid执行 
```
nsenter --target 6537 --mount --uts --ipc --net --pid  
```
### 9.进入容器内部
```

```
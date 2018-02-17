## 1.创建Dockerfile

在cd /home/目录下创建redis-test的目录,在此目录下创建Dockerfile文件,输入下列内容
```
FROM centos:latest
MAINTAINER Chris Chan "xxx@xxxx.com"
ENV REFRESHED_AT 2018-02-16
RUN yum -y update &&  yum -y install epel-release && yum -y install redis && yum -y install net-tools
EXPOSE 6379
ENTRYPOINT [ "/usr/bin/redis-server" ]
CMD []
```
其中这是


## 1.Docker Daemon

Docker引擎，就是运行在后台的一个守护进程，在我们启动它之后，我们就可以通过Docker客户端发送相关Docker的命令。

## 2.Docker Images

Docker镜像，这个就类似于我们在安装Windows时的镜像，只不过windows的镜像，在以前我们通常存在光盘上或者U盘里，这里的镜像我们通常会发布到Docker Registry

## 3.Docker Containers

Docker容器，在获取到Docker镜像之后，我们可以运行该镜像，此时便会启动一个Docker容器，该容器中运行镜像中的程序。如果把Docker镜像理解为一个类的话，那么Docker容器就是一个实例.


## 4.Docker Client

Docker客户端，我们安装完Docker之后，我们打开终端使用docker 相关命令进行操作，这些命令便是Docker客户端的命令，另外还有一个基于REST API的Docker客户端，REST API一般用于在开发一些基于Docker运维的系统中使用。


## 5.Docker Registry

Docker镜像注册中心，Docker的官网的注册中心为http://hub.docker.com。我们也可以自己搭建自己的注册中心。


以上是Docker的核心概念
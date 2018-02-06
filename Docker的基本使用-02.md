## Docker的基本使用
***

### 1.使用Docker镜像

Docker 运行容器前需要本地存在对应的镜像，如果本地不存在该镜像，Docker 会从镜像仓库下载该镜像。

#### 1.获取镜像

Docker Hub有众多高质量的镜像可以使用,

获取这些镜像的方式如下:

从Docker镜像仓库获取镜像的命令是docker pull.

查找镜像:

docker search xxx(比如:centos)

命令格式如下:
```
docker pull [选项] [Docker Registry 地址[:端口号]/]仓库名[:标签]
```
#### 1.安装mysql5.7
```
1. 安装mysql5.7的镜像
docker pull mysql:5.7
2. 配置信息(这也是启动mysql5.7的方式,如果你有需要关闭重启的话,命令在下面)
docker run -p 3306:3306 --name mysql5.7 -v /data/mysql5.7/conf:/etc/mysql/conf.d -v /data/mysql5.7/datadir:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=root -d mysql:5.7

如上所述:我们给他起的Tag名是mysql5.7 用户名:root 密码:root

3. 关闭mysql5.7
  docker stop mysql5.7
  docker rm mysql5.7
4. 再次利用步骤2的命令启动mysql

5.进入mysql5.7容器内部(这个-it后面是你起的Tag名)
docker exec -it mysql5.7 bash 

6. 接下来输入密码
  mysql -uroot -p
  root
7. 为所欲为吧.

8. 值得注意的一点是要创建一个文件夹和一个文件
  mkdir /etc/mysql/conf.d
 mysql是文件夹,conf.d是个文件.

将主机/data/mysql5.7/conf挂载到容器的/etc/mysql/conf.d

9. 推送到阿里云
docker login --username=157****7536 registry.cn-hangzhou.aliyuncs.com
docker tag f008d8ff927d registry.cn-hangzhou.aliyuncs.com/lyps/mysql5.7
docker push registry.cn-hangzhou.aliyuncs.com/lyps/mysql5.7

10. 不小心把容器关闭了.想重新启动
   此时你用docker ps -a能观察到你最近的容器使用记录.并且能捕捉到你的容器ID
    docker start/stop/restart<container> ：开启/停止/重启container
    docker start [container_id] ：再次运行某个container（包括历史container）
    docker attach [container_id]：连接一个正在运行的container实例（即实例必须为start状态，可以多个窗口同时attach一个container实例）
    docker start -i <container>：启动一个container并进入交互模式（相当于先start，在attach） 
11. 查看root密码

  docker容器启动时的root用户的密码是随机分配的。所以，通过这种方式就可以得到容器的root用户的密码了。
docker logs 5817938c3f6e 2>&1 | grep 'User: ' | tail -n1 

12. 进入Mysql容器内部
    docker exec -it mysql5.7 /bin/bash
13. 查看mysql的配置文件
    /etc/mysql/mysql.conf.d

 查看mysqld.cnf文件
   
[mysqld]
pid-file        = /var/run/mysqld/mysqld.pid
socket          = /var/run/mysqld/mysqld.sock
datadir         = /var/lib/mysql
#log-error      = /var/log/mysql/error.log
# By default we only accept connections from localhost
#bind-address   = 127.0.0.1
# Disabling symbolic-links is recommended to prevent assorted security risks
    
```
> 参考文章:

1. [使用阿里云加速](https://jingyan.baidu.com/article/647f0115eff9b57f2148a812.html)
2. [推送到阿里云](https://ninghao.net/video/3780)

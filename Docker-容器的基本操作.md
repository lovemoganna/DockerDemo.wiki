Docker容器的相关
***

## 以centos为例子展开说明
删除一个容器:
`docker rm  (后面跟centos在容器中的tag或者id)`

删除images，通过image的id来指定删除谁

`docker rmi <image id>`

强制删除镜像
`docker rmi -f <image id>`

运行并给容器起个名字
`docker run --name xxx centos /bin/echo/'hello'`
xxx就是你起的名

查看容器的日志

`docker logs xxx`
xxx就是你给容器起的名字

停止运行容器

`docker stop xxx`
xxx同上

重新启动容器

`docker restart xxx`
xxx同上

运行容器

`docker start xxx`

带交互的容器
`docker run --interactive --tty centos /bin/bash`

接下来你发现就会进入这个容器里面了,主机名就是这个容器的ID

在后台运行的容器
`docker run --detach centos`

利用docker ps 命令查看当前容器的id号

打开一个新的终端窗口:

查看日志
`docker logs --follow xxxx`

xxxx为刚才查出来的容器的id号

如果你在前一个终端里面输入`docker stop xxxx`(xxxx是当前容器的id号)

再次在后一个终端运行`docker logs --follow xxxx`会发现,没有日志显示了.


如果是Dockerfile构建的镜像

`docker bulid -t redis:3.2 .`就构建成功了名字为redis,tag为3.2的docker容器.
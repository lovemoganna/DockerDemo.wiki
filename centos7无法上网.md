## 天长地久,网络故障

我去,又来了网络故障了.

我在重启网络的时候,使用`service network restart`/`systemctl restart network`,出现下面的鬼东西.
故障展示:
```
Job for iptables.service failed because the control process exited with error code. See "systemctl status iptables.service" and "journalctl -xe" for details. 
```
前辈的经验:

```
解决方法：

运行下列命令：

chkconfig network off

chkconfig network on

service NetworkManager stop

service NetworkManager start

这命令的意思是：重新运行网络管理装置
```
## 参考文章

[Centos7不能上网](http://blog.csdn.net/qq_38042891/article/details/72576172)
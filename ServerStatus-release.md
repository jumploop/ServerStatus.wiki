### [ServerStatus CN Build 1.1.4](https://github.com/cppla/ServerStatus/releases/tag/1.1.4) [Latest](https://github.com/cppla/ServerStatus/releases/latest)
* 1、修复一个关键bug，解决了网络波动导致的错误宕机报警，宕机消息延迟15秒钟再次判断下线才会发送宕机告警。
* 2、屏蔽无用的nginx日志，减少不必要的docker日志输出，同时增强Nginx健康检查。

docker pull cppla/serverstatus:1.1.4

### [ServerStatus CN Build 1.1.2](https://github.com/cppla/ServerStatus/releases/tag/1.1.2)
*  1、增加网站 / 数据库 /指定服务 的监控，从服务标签页可以看到最近24小时网站 / 数据库 / 服务 的在线率监控。

docker pull cppla/serverstatus:1.1.2

### [ServerStatus CN Build 1.1.1](https://github.com/cppla/ServerStatus/releases/tag/1.1.1)
* 1、静态字符串参与断言计算，诸如：username/user/type/host/location，丰富限制条件和规则

  * "cpu>90&load_1>4&memory_total<33554432&name!='俄勒冈'"
  * "online4=0&online6=0&name!='俄勒冈'&username!='s02'"
  * "tcp_count>600&type='Oracle'"
* 2、增加一个第三方极简主题Light。

docker pull cppla/serverstatus:1.1.1

### [ServerStatus CN Build 1.1.0](https://github.com/cppla/ServerStatus/releases/tag/1.1.0)
修复一些bug，诸如以下等：

* 1、告警规则和自定义callbacl url特殊字符冲突

* 2、三网探测，客户端及时刷新dns

docker pull cppla/serverstatus:1.1.0

### [ServerStatus CN Build 1.0.9](https://github.com/cppla/ServerStatus/releases/tag/1.0.9)
* 1、加入实时告警的功能。
支持Telegram，Server酱，PushDeer，或自定义的GET URL。推荐使用PushDeer

* 2、你可以组合任何已知字段的表达式 [#180](https://github.com/cppla/ServerStatus/issues/180)
```
eg： 磁盘容量实用率超过95

(hdd_used/hdd_total)*100>95

eg： 宕机示例

online4=0&online6=0

eg： 服务器高负载
cpu>95&load_5>3
```

docker pull cppla/serverstatus:1.0.9

### [ServerStatus CN Build 1.0.8](https://github.com/cppla/ServerStatus/releases/tag/1.0.8)
* 1、加入实时IO统计功能

docker pull cppla/serverstatus:1.0.8

### [ServerStatus CN Build 1.0.7](https://github.com/cppla/ServerStatus/releases/tag/1.0.7)
* 1、加入月流量统计功能。
* 2、加入status.sh第三方部署脚本。
* 3、更多的css兼容性调整。

docker pull cppla/serverstatus:1.0.7

### [1.0.1 release](https://github.com/cppla/ServerStatus/releases/tag/1.0.1)
### ServerStatus CN Build 1.0.1
[#100](https://github.com/cppla/ServerStatus/pull/100) 更准确的网络丢包数据以及更快的数据收敛

docker pull cppla/serverstatus:1.0.1

### [1.0.0 release](https://github.com/cppla/ServerStatus/releases/tag/1.0.0)
### ServerStatus CN Build 1.0.0
first build version for probe VPS , Dedicated servers, ARM, Other Servers

docker pull cppla/serverstatus:1.0.0


## Reference
https://github.com/cppla/ServerStatus/releases
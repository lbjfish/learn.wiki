### 简介

ZooKeeper是一个分布式的，开放源码的分布式应用程序协调服务，是Google的Chubby一个开源的实现，是Hadoop和Hbase的重要组件。它是一个为分布式应用提供一致性服务的软件，提供的功能包括：配置维护、域名服务、分布式同步、组服务等。
ZooKeeper的目标就是封装好复杂易出错的关键服务，将简单易用的接口和性能高效、功能稳定的系统提供给用户。
ZooKeeper包含一个简单的原语集，提供Java和C的接口。
ZooKeeper代码版本中，提供了分布式独享锁、选举、队列的接口，代码在zookeeper-3.4.8\src\recipes。其中分布锁和队列有Java和C两个版本，选举只有Java版本。
### 下载

Apache官方下载地址：http://mirrors.hust.edu.cn/apache/zookeeper/

### 安装

解压到指定目录下    D:\soft\zookeeper-3.4.8
修改zoo_sample.cfg 文件名(D:\soft\zookeeper-3.4.8\conf) 为 zoo.cfg
主要修改一下日志位置，具体配置文件如下：
* dataDir=D:\\zookeeper-3.4.6\\data
* dataLogDir=D:\\zookeeper-3.4.6\\log
* #dataDir=/tmp/zookeeper
从上面代码可以看到添加了两行。在本机里。zookeeper放在D盘里，然后就添加了dataDir及dataLogDir两个变量。与此同时在zookeeper文件目录下新建data及log两个文件夹，如果不创建，后面运行脚本是地会报错。

完成后，进入bin目录，运行zkServer.cmd脚本，让后就可以在单机上将zookeeper跑起来了。
<br/>
![zookeeper_cfg](https://raw.githubusercontent.com/lbjfish/learn/master/lee20170821/images/zookeeper_cfg.PNG)

### 配置文件简单解析

* 1、tickTime：这个时间是作为 Zookeeper 服务器之间或客户端与服务器之间维持心跳的时间间隔，也就是每个 tickTime 时间就会发送一个心跳。
* 2、dataDir：顾名思义就是 Zookeeper 保存数据的目录，默认情况下，Zookeeper 将写数据的日志文件也保存在这个目录里。
* 3、dataLogDir：顾名思义就是 Zookeeper 保存日志文件的目录
* 4、clientPort：这个端口就是客户端连接 Zookeeper 服务器的端口，Zookeeper 会监听这个端口，接受客户端的访问请求。

### 启动
进入到bin目录，并且启动zkServer.cmd，这个脚本中会启动一个java进程：
![zookeeper启动界面](https://raw.githubusercontent.com/lbjfish/learn/master/lee20170821/images/221948529745825.png)

### 启动后jps可以看到QuorumPeerMain的进程：
![jps](https://raw.githubusercontent.com/lbjfish/learn/master/lee20170821/images/20160725225533900.png)

### 也可以启动客户端连接一下：
![客户端测试](https://raw.githubusercontent.com/lbjfish/learn/master/lee20170821/images/20160725225830983.png)
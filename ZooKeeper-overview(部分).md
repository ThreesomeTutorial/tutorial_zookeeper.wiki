### ZooKeeper: A Distributed Coordination Service for Distributed Applications
* zookeeper 是一个分布式、开源的协调服务，分布式应用程序可以通过它公共开的一组简单的原语，实现数据同步、配置管理、命名等更高级别的服务。它的数据模型类似文件系统的目录数结构。它运行在java环境下并绑定了c。
* 协调服务很难控制，特别容易出现竞争条件和死锁。zookeeper设计的动机就是解决分布式应用程序协调的复杂性.

### 节点以及临时节点
* 与标准的文件系统不同，每个节点即可以有数据也可以存在子节点。zookeeper像一个文件系统，每个节点也可以是一个目录（zookeeper存储协调数据：包括状态信息、配置信息、位置信息等等，所以每个节点存储的数据通常小与千字节）。我们使用znode来表示一个数据节点。
znode节点中保存了包括用于数据改变的版本号、时间戳、acl，通过这些信息可以实现缓存验证、同步更新。每次的数据变化，版本号都会递增。例如，客户在检索数据的时候同时会获得版本号。
* 存储在每个znode节点命名空间的数据的读写都是自动的。一个znode节点的所有数据可以读取也可以通过写来替换。
zookeeper还有中临时节点。这些节点会在随着节点session的创建而创建，随着session的结束而删除。临时节点在你某些场景中非常有用。

### simple api
 zookeeper提供一些简单的命令，包括：
* create
 * 创建一个节点
* delete
 * 删除一个节点
* exist
 * 判断一个节点是否存在
* get data
 * 获取节点数据
* set data
 * 将数据写入一个节点
* get children
 * 获取一个节点的孩子节点
* syn
 * 等待数据
* 获取更多命令详情，可以参考：

### perfomance
* zookeeper性能真的很好吗？它的开发人员通过yahoo的使用证明了它的高性能。
测试在一个2Ghz的骁龙服务器、两个stata 15k rpm的驱动器上进行，其中一个用于日志记录，快照写入操作系统的驱动器中。读写请求都是1k。服务个数决定zookeeper集群的大小，用大约30服务器模拟客户端请求，zk集群保证可以给客户提供链接（注：个人理解，加大请求量直到不能对外提供服务为止）。
* 测试的是读写的吞吐量：![](https://zookeeper.apache.org/doc/r3.3.3/images/zkperfRW-3.2.jpg)

* 结果：
* Failure and recovery of a follower
* Failure and recovery of a different follower
* Failure of the leader
* Failure and recovery of two followers
* Failure of another leader

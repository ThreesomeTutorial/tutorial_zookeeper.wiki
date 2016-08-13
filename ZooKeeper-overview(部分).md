### ZooKeeper: A Distributed Coordination Service for Distributed Applications
* zookeeper 是一个分布式、开源的协调服务，分布式应用程序可以通过它公共开的一组简单的原语，实现数据同步、配置管理、命名等更高级别的服务。它的数据模型类似文件系统的目录数结构。它运行在java环境下并绑定了c。
* 协调服务很难控制，特别容易出现竞争条件和死锁。zookeeper设计的动机就是解决分布式应用程序协调的复杂性.

### 设计目标
* 简单。ZooKeeper可以通过一个共享的命名空间(类似与一个标准的文件系统)来实现分布式系统的协同处理。命名空间有Znode组成，Znode用于注册数据，因此很像文件和目录。但是，与普通的文件系统不一样的是,ZooKeeper的数据存储在内存中，这也就意味着ZooKeeper能够实现高吞吐和低延时。
* ZooKeeper实现保证了高性能，高可用和严格的有序访问。ZooKeeper的性能说明它可以被用到大型的分布式系统中，ZooKeeper的可靠性保证了分布式系统不会出现单点故障。ZooKeeper严格的有序访问意味着客户端可以使用它来实现负责的同步原语(分布式锁)。
* 复制。ZooKeeper的设计目标是可以通过复制到多台机器上构成一个整体来完成分布式协同处理。
![](https://zookeeper.apache.org/doc/r3.3.3/images/zkservice.jpg)
* 构造ZooKeeper服务的服务器直接可以知道彼此的存在(可以彼此通信，可以彼此知道在线吗？如何做到的？)。他们维护了一个状态的内存镜像，事务日志和持久化存储的镜像。服务集群中的多数机器是可用的，那ZooKeeper服务就是可用的。
* 客户端连接一台的ZooKeeper服务器。客户端通过发送请求，获得响应，获取Watch事件(暂时没搞明白啥事Watch事件)和发送心跳来维持一个TCP连接。如果服务器的TCP连接中断，那么客户端将去与另一台服务器建立连接。
* 有序。ZooKeeper服务器彼此通过一个数字更新所有ZooKeeper事务的顺序。可以通过这个顺序来实现高度抽象，像是同步原语。
* 快速。ZooKeeper在处理的读请求时特别快。ZooKeeper应用运行在成千上万台机器上，当读比写更普遍时(以10:1的比例)，它执行的更好。

### TODO

### 节点以及临时节点
* 与标准的文件系统不同，每个节点即可以有数据也可以存在子节点。zookeeper像一个文件系统，每个节点也可以是一个目录（zookeeper存储协调数据：包括状态信息、配置信息、位置信息等等，所以每个节点存储的数据通常小与千字节）。我们使用znode来表示一个数据节点。
znode节点中保存了包括用于数据改变的版本号、时间戳、acl，通过这些信息可以实现缓存验证、同步更新。每次的数据变化，版本号都会递增。例如，客户在检索数据的时候同时会获得版本号。
* 存储在每个znode节点命名空间的数据的读写都是自动的。一个znode节点的所有数据可以读取也可以通过写来替换。
zookeeper还有中临时节点。这些节点会在随着节点session的创建而创建，随着session的结束而删除。临时节点在你某些场景中非常有用。

### 带条件的更新和监听机制
ZooKeeper支持监听的概念。客户端可以设置一个Znode的监听器。当Znode改变时，监听器可能会被触发或者被移除(怎么还会被移除啊，这个移除在具体什么时候移除)。当监听器被触发时，客户端会收到一个数据包说Znode被改变了。如果一个客户端和ZooKeeper服务器端的连接断开时，客户端会收到一个本地通知。最后一句话没看懂。

### TODO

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

### 实现
* ZooKeeper组件展示了ZooKeeper服务的高层组件。除了request processor，组成zookeeper服务的每个server都会在本地备份其它组件的拷贝
![](https://zookeeper.apache.org/doc/r3.3.3/images/zkcomponents.jpg)
* 可复制的数据库由一个内存数据库，它包含整个的数据树。更新操作会记录到磁盘上用来故障恢复，并且写操作在作用到内存数据库之前会被串行化的记录到磁盘上。
* 每一个ZooKeeper服务器都可以为客户端提供服务。但客户端通过连接一台服务器来提交请求。读请求可以被本地化的每一个数据库提供服务。改变服务器状态的请求，写请求会被一个一致性的协议处理。
* 作为一致性协议的一部分，来自客户端的所有写请求都被转发到一个唯一的服务器(Leader)。剩下的ZooKeeper服务器(Follower)接收来自Leader的消息提案并且协商消息的分发。消息层负责在Leader故障时替换Leader和在Leader和Followers之间进行同步。
* ZooKeeper使用一种定制的原子消息协议(这个协议应该是核心吧)。由于消息层是原子的。ZooKeeper能够保证服务器之间的一致性。当Leader接收到一个写请求时，它会将写处理和状态的转变放在一个事务里，并在最终形成一个新的状态。

### TODO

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

### 可靠性
* 为了展示系统在植入失败时超时的情况，我们在7台服务器上运行了ZooKeeper服务。在先到相同的服务饱和下同时有30%的写操作。
![](https://zookeeper.apache.org/doc/r3.3.3/images/zkperfreliability.jpg)
* 图中定义的事件：
 * 1.follower的失效和恢复.
 * 2.不同的follower失效和恢复
 * 3.leader的失效.
 * 4.两个follower同时失效和恢复.
 * 5.另一个leader失效.
* 这张图中有一些重要的观测值.首先，如果followers失效并快速恢复,zookeeper可以持续保持高吞吐而不受影响;最重要的是，leader推举算法允许系统快速恢复以防止吞吐大幅度下降.在我们的观测中,zookeeper只花费不到200ms来推举一个新的leader;第三点,当follower恢复并开始处理请求时,zookeeper的吞吐也会回升.

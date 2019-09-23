## 第1阶段：初级PHP程序员
标准：可以独立完成简单的需求

### Linux

* 常见的文件操作，进程，端口，磁盘，vim,权限，crontab; 
* 会写简单的shell脚本。
    
### Nginx
* 可部署nginx+php_fpm; 
* 理解nginx的基本功能。

### MySQL 
* 可通过命令行管理mysql； 
* 建库，建表，并知道字段类型的区别； 
* 熟悉基本的管理命令； 
* 知道SQL 注入。

### Redis
* 环境搭建
* 可设置密码
* 命令行操作Redis命令

### PHP
* 会使用开源库，操作 mysql,redis,json,xml； 
* 了解框架的基本原理（路由，MVC，类库加载，数据库类等），会写简单的MVC框架，封装简单的数据库操作类； 
* 熟悉使用2个以上常见的PHP框架（ThinkPHP、Zendframework、Yii、Yaf等）； 
* 编码规范
* 会话机制（Cookie，Session）

### web大前端
* 熟悉 CSS+JavaScript+H5+Ajax用法; 
* 了解 Vue.js与原生H5的区别。

## 第2阶段：中级PHP程序员

标准：可以独立完成复杂需求，可改造出适合团队的框架，熟悉性能优化流程，会借助常见的开源软件来解决项目中的问题。

### Linux: 
* 熟练编写Shell,python脚本
* 熟练Linux软件的编译方法，熟练根据源码安装Linux软件
* 熟练PHP进程的性能优化流程（PHP,Mysql,linux,memery,cpu,tcpdump）
* 网络编程（Socket,epoll,select）
* 协议（Http/Https/Tcpip/Udp）
* 常见编码（2个以上）：protobuf,json,thirft
* 了解开发流程规范：git/gerrit,docker
### 开源软件
* Mysql,Redis,RabbitMq,kafka,ES，ELK，Zabbix，Zipkin，LevelDb 了解5个以上

### Mysql 
* 分库分表
* 高可用
* 慢查询
* 读写分离，数据同步
* 索引优化
* B+Tree，存储原理，索引原理

### 网络编程
* Swoole 
* Nginx->php-fpm 网络模型,进程管理
* 同步编程，异步编程
* 了解多进程，多线程，协程 
* socket 编程
* 深入理解Http
* WebSocket

### Redis
* 常用数据结构
* 集群机制
* 事务、RDB、AOF等机制
   
### PHP
* 设计模式
* 生命周期管理
* 进程管理
* OpCache原理
* 源码编译，扩展
* 可对框架做改造
* 了解PSR7规范

### C/C++ /Java： 
* 了解语言特性
* 常见数据结构,指针、数组操作、字符串、常规标准API）和数据结构（链表、树、哈希、队列）

### 系统设计及运营
* 压力测试（对性能，延时有概念）
* 单元测试
* 系统日志规范
* 监控体系
* Oauth2.0
* 接口设计
* 密码存储
   
  
### 系统安全
* sql注入
* xss攻击
* https原理

### 第三阶段：高级PHP程序员

目标：可以完成复杂的系统设计，对系统性能有更高要求（可以借助其它语言解决问题），对系统运营有一定的概念（日志，监控，埋点，发布，灰度，敏捷开发流程）

1. Linux：


2. 网络编程
   常见微服务框架及原理（例如：zookeeper,histrix,feigo,rpc，robbin,netty等原理）
   会使用至少一个Rpc框架
   写连接池
   长连接
   高可用

3. MySQL/Redis：
   对MySQL的核心关键技术比较熟悉，比如事务机制（隔离级别、锁等）、对触发器、分区等技术有一定了解和应用  
   MVCC
   高可用方案
   中间件


8. 其他领域语言学习：
在基础的PHP/C/C++语言方面有基本积累，建议在当前阶段可以尝试学习不同的编程语言，看个人兴趣爱好，脚本类语言可以学学 Python/Ruby 之类的，函数式编程语言可以试试 Lisp/Haskell/Scala/Erlang 之类的，静态语言可以试试 ;" /> 


10. 系统设计：
系统设计在第二阶段的基础之上，能够应用掌握的经验技能，设计出比较复杂的中大型系统，能够解决大部分线上的各种复杂系统的问题，完成类似 浏览器 -> CDN -> 负载均衡 ->接入层 -> Nginx+PHP -> 业务缓存 -> 数据库 -> 各路复杂后端RPC交互（存储后端、逻辑后端、反作弊后端、外部服务） -> 更多后端 酱紫的复杂业务；能够支撑每天数千万到数亿流量网站的正常开发维护工作。

11.理解微服务，理解Rpc（Thirft）框架，理解高可用；
12. 理解多线程，多进程，进程间通讯

### 架构师
目标：主导过大型系统的设计 ，有参考多次分享。
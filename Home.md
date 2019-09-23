### 第1阶段：初级PHP程序员

目标：能在linux搭建开发环境（Nginx,Mysql,PHP,Redis），会使用TP框架开发简单的需求
时间：两年左右。

1.Linux： 
    常见的文件操作，进程，端口，磁盘，VI,权限，crontab
    会写简单的shell脚本； 

2.Nginx： 
    做到能够安装配置nginx+php，知道基本的nginx核心配置选项，知道 server/fastcgi_pass/access_log 等基础配置，目标是能够让nginx+php_fpm顺利工作。

3.MySQL： 
    会搭建mysql，并设置密码，会常见的数据库管理命令，了解常见字段编码的区别，知道不同字段类型的区别； 熟悉命令行操作; 
    SQL 注入。

4.PHP：
    会使用开源库，操作 mysql,redis,json,xml； 
    了解框架路由，MVC，类库加载等原理，会写简单的路由，mvc框架； 
    熟悉2个以上常见的PHP框架（ThinkPHP、Zendframework、Yii、Yaf等）； 
    编码规范
    会话机制

5.web大前端：
    要熟悉DIV+CSS+JavaScript+H5+Ajax用法，了解 Vue.js、React.js、Angular.js 与原生的区别。

6.开发系统设计：
    最好能够独立完成小型系统的基本设计，其中包括简单的数据库设计，能够完成基本的：浏览器 -> Nginx+PHP -> 数据库 架构的设计开发工作；


### 第2阶段：中级PHP程序员

    重点：提高针对LNMP的技能，能够更全面的对LNMP有熟练的应用。
    目标：能够独立完复杂需求，能够追查解决大部分遇到的开发和线上环境的问题；能够独立承担中型系统的构架和开发工作；能够在大型系统中承担某个中型模块的开发工作；

1. Linux: 
     在第一阶段的基础上面，能够流畅的使用Shell脚本来完成很多自动化的工作；
     能够通过源码编译相关软件； 
     熟悉PHP经常的系统优化流程(php,mysql索引优化,linux内存，磁盘,cpu相关命令,tcpdump)；
     网络编程（Socket,epoll,select）
     协议（Http/Https/Tcpip/Udp）
     常见编码（2个以上）：protobuf,json,thirft
     了解开发流程规范：git/gerrit,docker
2. 开源软件
     Mysql,Redis,RabbitMq,kafka,ES，ELK，Zabbix，Zipkin，LevelDb 了解5个以上

3. Mysql 
    分库分表
    高可用
    慢查询
    读写分离，数据同步
    索引优化
    B+Tree，存储原理，索引原理

4. 网络编程
   Swoole 
   Nginx->php-fpm 网络模型,进程管理
   同步编程，异步编程
   了解多进程，多线程，协程 
   socket 编程
   深入理解Http
   WebSocket

5. Redis
   常用数据结构
   集群机制
   事务、RDB、AOF等机制
   
6. PHP
   设计模式
   生命周期管理
   进程管理
   OpCache原理
   源码编译，扩展
   可对框架做改造
   了解PSR7规范

7. C/C++ /Java： 
   了解语言特性
   常见数据结构,指针、数组操作、字符串、常规标准API）和数据结构（链表、树、哈希、队列）

8. 系统设计及运营
   压力测试（对性能，延时有概念）
   单元测试
   系统日志规范
   监控体系
   Oauth2.0
   接口设计
   密码存储
   
  
9. 系统安全
   sql注入
   xss攻击
   https原理

### 第三阶段：高级PHP程序员

重点：除了基本的LNMP程序，还能够在某个方向或领域有深入学习。（纵深维度发展）
目标：可以完成中型系统设计和开发工作，并可以接触Java/C++/go框架解决简单问题； 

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
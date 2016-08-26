
##### 存储引擎：
* 存储引擎是基于表，而不是数据库
* InnoDB（面向OLTP）
    * 支持事务
    * 行锁
    * 支持外键
    * 支持非锁定读
    * 默认隔离级别REPEATABLE（使用next-key locking避免幻读）
    * 支持全文索引（1.2 +）
    * 支持MVCC
    * B+树 聚集所有
* MyIASM（面向OLAP）
    * 不支持事务
    * 不支持外键
    * 不支持MVCC
    * 表锁
    * 支持全文索引
    * B+树 非聚集索引


##### InnoDB体系架构：
* 后台线程
    * Master Thread
    * IO Thread
    * Purge Thread
    * Page Cleaner Thread
* CheckPoint技术
* 关键特性
    * 插入缓冲
    * 二次写
    * 自适应哈希索引
    * 异步IO
    * 刷新邻接页

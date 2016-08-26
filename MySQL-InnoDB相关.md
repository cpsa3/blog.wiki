
存储引擎
------
存储引擎是基于表，而不是数据库

* InnoDB（面向OLTP）
    * 支持事务
    * 行锁
    * 支持外键
    * 支持非锁定读
    * 默认隔离级别REPEATABLE（使用next-key locking避免幻读）
    * 支持全文索引（1.2 +）
    * 支持MVCC
    * B+树 聚集索引
* MyIASM（面向OLAP）
    * 不支持事务
    * 不支持外键
    * 不支持MVCC
    * 表锁
    * 支持全文索引
    * B+树 非聚集索引


InnoDB体系架构
------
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

表
------

![](http://ww4.sinaimg.cn/mw690/a295e8d7gw1f775y0t3kjj20m20diacx.jpg)

* 索引组织表
    * InnoDB中，表都是根据主键顺序组织存放
* 逻辑存储结构
    * 表空间
        * 如果启用参数innodb_file_per_table，则每张表内的数据单独存放一个表空间。（默认共享一个表空间）
    * 段
        * 数据即索引，索引即数据（数据段即为B+树的叶子节点，索引段即为B+树的非索引节点）
    * 区
        * 由连续页组成的空间，任何情况下每个区的大小都为1M
    * 页
        * InnoDB磁盘管理的最小单位。默认每页16KB
    * 行
        * InnoDB数据按行存放
        * 行记录格式
            * Compact
            * Redundant
            * Compressed
            * Dynamic

锁机制
------
锁用于实现事务隔离性要求，使事务可以并发工作

标准行级锁

* 共享锁（S Lock）：允许事务读取一行数据
* 排他锁（X Lock）：允许事务删除、更新一行数据

意向锁

* 意向共享锁（IS Lock）：事务想要获得一个表中某几行的共享锁
* 意向排他锁（IX Lock）：事务想要获得一个表中某几行的排它锁

锁兼容性

|  | X | IX  | S | IS |
| :------------ | :------------ |:---------------|:-----|:-----|
| X | n | n | n | n |
| IX | n | y | n | y |
| S | n | n | y | y |
| IS | n | y | y | y |

非一致性锁定读（默认）

* 原理：通过行多版本控制的方式读取当前执行时间数据库中行的数据。（快照数据）
* 目的：提高并发性
* 不同事务隔离级别读取方式不同
    * READ COMMITTED（会幻读）
        * 总是读取最新一份快照
    * REPEATABLE READ
        * 总是读取事务开始时的行数据版本

一致性锁定读

* SELECT … FOR UPDATE
    * 对行记录加X锁
* SELECT … LOCK IN SHARE MODE
    * 对行记录加S锁

锁算法

* Record Lock：单个行记录上的锁
* Gap Lock：间隙锁，锁定一个范围，但不包含记录本身
* Next-Key Lock：Gap Lock + Record Lock，锁定一个范围，并锁定记录本身
* 注意
    * 当查询的索引含有唯一属性时，会对Next-Key Lock进行优化，降级为Record Lock
    * InnoDB会对辅助索引下一个键值加上gap lock
    * Gap lock 的作用是为了阻止多个事务将记录插入到同一个范围内（幻读现象）

幻读（Phantom Problem）

* 概念：是指在同一个事务下，连续执行两次同样的SQL语句可能导致不同的结果，第二次SQL语句可能返回之前不存在的行
* 避免方式：InnoDB在默认隔离级别（REPEATABLE READ）下采用Next-Key Locking的算法避免幻读问题。其他数据库（oracle）需要在SERIALIZABLE的隔离级别下才能解决幻读问题
* 注意：InnoDB在 READ COMMITTED隔离级别下，仅采用Record Lock

锁问题

* 脏读
	* 现象：脏读即一个事务可以读取到另一事务中未提交的数据
	* 原因：read uncommitted
* 不可重复读
	* 现象：事务A读取到另一个事务B提交的更改数据
* 幻读
	* 现象：事务A读取到另一个事务B提交的新增数据
	* 解决：使用Next-Key Locking避免幻读
* 更新丢失
	* 原因：两个事务同时更新一条记录
	* 解决：对读取记录加X锁

| 隔离级别 | 脏读  | 不可重复读 | 幻读 |
| :------------ |:---------------|:-----|:-----|
| 读未提交（Read Uncommitted）| yes | yes | yes |
| 读已提交（Read Committed）| no| no| yes |
| 可重复读（Repeatable Read）| no | no | **no** |
| 可串行化（Serializable）| no | no | no |

> InnoDB在REPEATABLE READ下采用了Next-Key Locking算法避免幻读问题。

阻塞

* 概念：不同锁的兼容性关系，有些事务中的锁需要等待另一个事务中的锁释放它占用的资源。阻塞并不是坏事，其是为了保证事务可以并发且正常运行。

死锁

* 概念：两个或两个以上事务在执行过程中，因争夺资源而造成互相等待的现象。
* 解决：最简单的方法即超时。互相等待到一定时间阈值时，其中一个事务回滚，另一个继续执行。
* 检查机制：wait-for graph（等待图）
* 其他
	* 死锁只存在于并发状态下，串行不可能出现死锁
	* InnoDB不会回滚大部分错误异常，死锁除外

锁升级

- 概念：指将当前锁的粒度降低（行锁升级为页锁 或 页锁升级为表锁）
- 如果数据库（SQL Server）设计中认为锁是一种稀有资源，为避免开销，会频繁出现锁升级现象
- InnoDB不存在锁升级问题，因为其不是根据每个记录来产生行锁，而是根据每个事务访问的每个页对锁进行管理，采用位图方式。（因此不管一个事务锁住页中一个记录还是多个记录，其开销是一致的）



------
参考 

> http://dev.mysql.com/doc/refman/5.6/en/innodb-locking.html
 * [字符集](#字符集)
 * [库](#库)
 * [表](#表)
    * [存储引擎](#存储引擎)
 * [字段](#字段)
   * [通用命名方法](#通用命名方法)
 * [索引](#索引)
 * [分区](#分区)
 * [查询](#查询)

#字符集
如无特殊需要，所有的库、表、字段、内容均应采用UTF-8字符集。

#库
数据库名称使用小写单词，多个单词之间使用下划线（`_`）连接：
~~~
db_wechat
db_club
tld_web_log
tld_app
~~~
如上所示，可以在数据库前面加入相应的前缀，表明不同的应用分组。

##存储引擎
优先选用`InnoDB`，对读写速度要求高的可以采用`MyISAM`。

#表
数据表名称使用小写单词，多个单词之间使用下划线（`_`）连接：
~~~
users
products
admin_logs
~~~
如上所示，通常命名中要加入名词的复数形式。

#字段
字段名称使用小写单词，多个单词之间使用下划线（`_`）连接：
~~~
users.
  id 
  name
  created_at
~~~

##通用命名方法
* `xxx_at` - 事件发生的时间戳，常用：`created_at`、`modified_at`（主要用于文件修改）、`updated_at`（其他类型的修改）
* `count_xxx` - 数量，一般使用复数形式，常用：`count_views`、`count_downloads`、`count_users`
* `is_xxx` - 判断，一般使用形容词、名词或过去式，常用：`is_visible`、`is_admin`、`is_created`
* `state` - 状态，可以使用0、1、2 ...等值表示不同的状态
* 分组：同种类型的字段需要进行分组，比如`user_id`、`user_name`

更多的可用的命名可以参考[词汇表](词汇表)。

#索引
所有查询应该均要使用到索引，可以用`explain [SQL]`来检查一个查询语句是否使用了索引。

非特殊情况，禁止使用外键约束，转而在应用层保证数据一致性。

#分区
单表行数最大不能超过200万行，如果超过200行可以考虑使用[分区](http://dev.mysql.com/doc/refman/5.7/en/partitioning.html)。

#查询
##关键词
所有关键词、保留字都使用大写形式：
~~~sql
SELECT * FROM users
~~~

##select
查询单行数据的时候，必须加入`LIMIT 1`：
~~~sql
SELECT * FROM users WHERE id=1024 LIMIT 1
~~~

`SELECT`字段时逗号（`,`）后面需要加入空格：
~~~sql
SELECT name, age, gender FROM users WHERE id=1024 LIMIT 1
~~~

##delete
所有`delete`语句必须加入`WHERE`条件：
~~~sql
DELETE FROM books WHERE id=100 LIMIT 1
~~~

在实际应用中，应尽量避免执行`DELETE`，而是使用`is_deleted`字段来标记某行记录是否已经被删除。

##update
所有`update`语句必须加入`WHERE`条件：
~~~sql
UPDATE books SET name='Learn PHP in 24 Hours' WHERE id=100 LIMIT 1
~~~
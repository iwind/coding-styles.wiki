 * [库](#库)
 * [表](#表)
 * [字段](#字段)
   * [通用命名方法](#通用命名方法)
 * [索引](#索引)
 * [查询](#查询)

#库
数据库名称使用小写单词，多个单词之间使用下划线（`_`）连接：
~~~
db_wechat
db_club
tld_web_log
tld_app
~~~
如上所示，可以在数据库前面加入相应的前缀，表明不同的应用分组。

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

#索引

#查询


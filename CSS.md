* HTML
* 目录
* 文件
* 引用
* 通用风格
* 命名
* 注释

#HTML
`CSS`要和[HTML](HTML)结合起来一起用。

#目录
CSS的目录名使用小写单词表示，如果有多个单词，则使用点（`.`）连接起来：
~~~
css/
   admin/
   front/
      4s.car/
~~~

目录名优先选择`css`。

#文件
需要为每个功能模块提供一个CSS文件，文件名使用小写单词表示，如果有多个单词，则使用点（`.`）连接起来：
~~~
css/
   index.css
   shop.css
   cart.list.css
~~~

#引用

##引入文件
使用以下代码引入CSS文件：
~~~html
<link rel="stylesheet" type="text/css" href="/css/main.css" media="all"/>
~~~

##内嵌代码
在HTML中使用以下代码书写内嵌的CSS样式：
~~~html
<style type="text/css">
.main {
	width: 960px;
	margin: auto;
	overflow: hidden;
}
</style>
~~~

#通用风格
CSS定义的通用风格为：
~~~css
.main {
	color: red;
	font-size: 12px;
}
~~~
每一个属性定义前面加入`\t`符号。

#命名
非特殊情况，所有CSS属性都应该为小写：

#注释
* [HTML](#HTML)
* [目录](#目录)
* [文件](#文件)
* [引用](#引用)
* [通用风格](#通用风格)
* [命名](#命名)
* [注释](#注释)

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

##编码
文件内容必须是`UTF-8`编码。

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
.a, .link {
	color: blue;
}
~~~
每一个属性定义前面加入`\t`符号。

#命名
`CSS`中所有文件或者属性的命名都必须是有意义的，一般不允许使用拼音。非特殊情况，所有CSS属性都应该为小写，多个单词之间使用横杠（`-`）连接：
~~~css
.main {
	color: #cccccc;
}
.shop-name {

}
~~~

##前缀
非全局的样式通常根据功能加入前缀：
~~~css
.shop-name {

}
.shop-name {

}
.shop-logo {

}
~~~

#注释
在必要说明设计意图或者每一块功能开始的地方需要添加注释：
~~~css
/* 整体框架 */
.main {
	width: 960px;
}
.main .body {

}

/* 链接 */
a {
	font-size: 12px;
	color: blue;
}
a:active {
	background: #ccc;
}
~~~

如果需要对单独的某个属性进行注释，可以用：
~~~css
a.bg {
	background: #000; /* 特殊背景色 */
}
~~~

#引号
所有引号都使用双引号：
~~~css
a {
	font-family: "Microsoft yahei", "simhei", "arial"
}
~~~
如上例所示，所有逗号（`,`）后面也要加入空格。
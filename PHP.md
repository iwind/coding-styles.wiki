* [基本原则](#基本原则)
* [目录](#目录)
* [文件](#文件)
* [变量](#变量)
* [常量](#常量)
* [函数](#函数)
* [命名空间](#命名空间)
* [类](类)
 * [成员（属性）](#成员（属性）)
 * [方法](#方法)
* [接口](#接口) 
* [代码块](#代码块)
* [语句](语句)
* [注释](#注释)
* [杂项](#杂项)
* [常用词汇](#常用词汇)

#基本原则
在编写PHP程序时，主要遵循以下几个原则：
* 最简化：切忌把程序设计成封装层次过深或者命名冗长的代码，如果完成一个工作，需要大于3个类的组合，那你可能就要考虑修改自己的设计了。
* 规则大于配置：尽量把程序做成只要遵循一定的规则就可以使用，不需要过多的配置。
* 最小化API：一个类或一个函数应该只提供最有必要的接口，不要试图让一个代码为了“强大”而写了非常多无用的东西。

#目录
非特殊情况，所有目录应该都是小写英文、数字、下划线的组合。比如：
~~~
bin/
resources/
web/
  public/
~~~

#文件
类文件、接口文件名和类名（接口名）要一致：
~~~
node/
  Aggregation.php
  Node.php
  TaskDelegate.php
  WorkerProcess.php
~~~

普通的php脚本使用小写文件名：
~~~
scripts/
  check.php
  dispatch.php
  sync.php
~~~

##PHP标记
PHP标记要写完整的开始和结束：
~~~php
<?php

// 这里写代码

?>
~~~

#变量
变量名使用首字母为小写的驼峰命名法：
~~~php
$config = [1, 2, 3];
$dbConfigFile = PP_ROOT . "/configs/db.php";
~~~

#常量
常量使用大写字母（和数字）用下划线（_）连接，并且加上前缀：
~~~php
define("PP_WEB", PP_ROOT . "/web");
define("PP_LANG", "zh_cn");
~~~

应禁止不加前缀的（比如上面的PP_）常量。

#函数
这里和类方法不同，函数使用小写的单词以下划线连接，并且加入前缀，比如：
~~~

~~~

除了框架程序外，应禁止不加前缀的函数。

#命名空间

#类

##成员（属性）

##方法

#接口

#代码块

#语句

##if
##switch
##for
##foreach
##try/catch

##数组

#注释
#杂项
##字符串

##花括号


##缩进
代码中的缩进使用Tab表示：
~~~php
	$ppConfigFile = PP_ROOT . "/deploy/pp.php";
	if (!is_file($ppConfigFile)) {
		$this->println("deploy config file '{$ppConfigFile}' not found");
		return;
	}
~~~

#常用词汇
#通用
get set with by for on in contains read write put remove delete update save param attr count offset size data date time one find

#业务
user comment rating article body title subject content 
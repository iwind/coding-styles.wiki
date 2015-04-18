* [基本原则](#基本原则)
* [目录](#目录)
* [文件](#文件)
* [变量](#变量)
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
 * 通用：get set with by for on in contains read write put remove delete update save param attr count offset size data date time one find
 * 业务：user comment rating article body title subject content 

#基本原则
在编写PHP程序时，主要遵循以下几个原则：
* 最简化：切忌把程序设计成封装层次过深或者命名冗长的代码，如果完成一个工作，需要大于3个类的组合，那你可能就要考虑修改自己的设计了。
* 规则大于配置：尽量把程序做成只要遵循一定的规则就可以使用，不需要过多的配置。
* 最小化API：一个类或一个函数应该只提供最有必要的接口，不要试图让一个代码为了“强大”而写了非常多无用的东西。

#目录

#文件

##PHP标记

#变量

#函数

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

##常量

#常用词汇
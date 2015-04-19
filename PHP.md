* [基本原则](#基本原则)
* [目录](#目录)
* [文件](#文件)
* [变量](#变量)
* [常量](#常量)
* [函数](#函数)
* [命名空间](#命名空间)
* [类](#类)
 * [类名](#类名)
 * [访问权限](#访问权限)
 * [成员（属性）](#成员（属性）)
 * [静态成员](#静态成员)
 * [常量成员](#常量成员)
 * [方法](#方法)
 * [getter & setter](#getter--setter)
 * [静态方法](#静态方法)
* [接口](#接口) 
* [代码块](#代码块)
* [语句](#语句)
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
~~~php
function pp_filter_param($param, $filter = true) {
	...
	return $param;
}
~~~

参数列表后的花括号（{），要和参数列表在同一行，且用空格分开：
~~~php
function pp_lang($code) {
  ...
} 
~~~

除了框架程序外，应禁止不加前缀的函数。

#参数列表
无论是函数或者方法的参数定义和使用，参数名的命名都和[变量](#变量)命名一致，且逗号后用空格分隔：
~~~php
function pp_error($code, array $params = array(), $exit = true)
substr($fullPath, strlen(PP_LIBS) + 1)
~~~

#命名空间
命名空间使用小写：
~~~php
namespace pp\app\commands;
namespace pp\dc\node;
~~~

#类

#类名
使用单词首字母大写的命名方法：
~~~php
class WorkerProcess {

}
~~~

##访问权限
类中的所有组成部分都需要加上访问权限：
~~~php
private $_worker;
protected $_worker;
public $worker;

public function setData($data) {
	$this->_data = $data;
}

~~~

具体到应用层面，子类可以继承使用的，用protected；不需要继承就可以使用且用意公开的使用public。

##成员（属性）
类成员命名方式和[变量](#变量)命名方式基本一致，但私有成员和保护成员需要以下划线开头：
~~~php
class Result {
	private $_id = null;
	protected $_data;
}
~~~

##静态成员
静态成员除了加入`static`之外，其余的和普通成员一致：
~~~php
private static $_storages = [];
public static $instances = [];
~~~

##常量成员
常量成员使用大写单词，用下划线组合：
~~~php
class Query {
	const ACTION_FIND = 1;
	const ACTION_DELETE = 2;
	const ACTION_INSERT = 3;
	const ACTION_SAVE = 4;
	const ACTION_EXEC = 5;
}
~~~

##方法
方法使用首字母小写的驼峰命名法：
~~~php
public function groupByOrder($group, $order = null) {
	
}
~~~

如果是私有（private）方法和保护（protected）方法，使用下划线开头：
~~~php
private function _likeExpr($attr, $expr) {

}
~~~

###getter & setter
####setter
`Setter`使用`set+xxx`表示：
~~~php
public function setDb($db) {
   ...
}
~~~

####getter
与Java语言不同，`Getter`不需要加入`get`：
~~~php
class User {
	public function name() {
		
	} 
	
	public function avatar() {
		
	}
	
	public function countPages() {
		
	} 
}
~~~

但静态方法中的`getter`需要加`get`：
~~~~
public static function getDbs() {

}
~~~

##静态方法
静态方法基本和[实例方法](#方法)一致：
~~~php
public static function service($storage = "default") {

}

private static function _add($data) {

}
~~~~

####is
形容词的成员可以用`isXxx`来获取：
~~~php
public function isManager() {
	return true;
}
~~~

#接口
接口和类实现基本一致，只不过所有方法都应该是public：
~~~php
interface Storage {
	const TYPE = "STORAGE";

	public function write($data);
	public function read($dataId);
}
~~~

#代码块
每一组不同的功能代码应该使用空行分隔： 
~~~php
public function query() {
	//ID
	$wheres = $this->_wheres;
	if (!is_null($this->_id)) {
		...
	}

	//attrs
	if (!empty($this->_attrs)) {
		...
	}

	//where
	if ($this->_action != self::ACTION_INSERT && !empty($wheres)) {
		...
	}

	//orders
	if (!empty($this->_orders)) {
		...
	}

	//limit & offset
	if ($this->_limit > -1) {
		...
	}
}
~~~

每一个函数、方法定义块之间都要用空行分隔：
~~~php
public function desc($field = null) {
	...
}

public function order($orders) {
	...
}

public function limit($limit) {
	...
}

~~~

#语句

##if
##switch
##for
##foreach
##try/catch

##闭包

##数组

#注释
#杂项
##字符串

##符号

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
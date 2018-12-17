* [基本原则](#基本原则)
* [目录](#目录)
* [文件](#文件)
  * [引入](#引入)
  * [字符集](#字符集)
* [符号](#符号)
 * [逗号](#逗号)
 * [分号](#分号)
 * [花括号](#花括号)
* [变量](#变量)
* [常量](#常量)
* [函数](#函数)
* [参数列表](#参数列表)
* [类](#类)
 * [类名](#类名)
 * [成员](#成员)
 * [类常量](#类常量)
 * [方法](#方法)
 * [self](#self)
* [对象](#对象)
* [数据类型](#数据类型)
  * [字符串](字符串)
  * [数组](#数组)
* [语句](#语句)
 * [if](#if)
 * [三元操作符](#三元操作符)
 * [switch](#switch)
 * [for](#for)
 * [while](#while)
 * [try/catch](#trycatch)
* [注释](#注释)
* [缩进](#缩进)

# 基本原则
设计Javascript程序时有以下几个原则：
* 简单易用：无需使用过多的函数组合，即可完成工作
* 基于对象：尽可能在对象本身加入新的方法，避免过程式写法，比如`dom.find()`比`dom_find(dom)`好
* 高度兼容：时刻考虑到代码在各个浏览器中的兼容性

# 目录
非特殊情况，所有目录应该都是小写英文、数字、下划线的组合。比如：
~~~
js/
  editor/
  ui/
~~~

如果目录是可数名词，一般加入s：
~~~
js/
  plugins/
  modules/
~~~

# 文件
文件名采用小写文件名，多个单词之间用点（`.`）连接：
~~~
jquery.js
pp.js
pp.data.js
~~~

如上例中的`pp.`所示，不同功能的Javascript文件应该加入前缀表示分组。

## 引入
在HTML中使用以下形式引入Javascript脚本文件：
~~~html
<script type="text/javascript" src="js/jquery.js"></script>
<script type="text/javascript" src="js/pp.js"></script>
~~~

如果需要直接在HTML写入代码，可以：
~~~html
<script type="text/javascript">
    //这里写入代码
</script>
~~~

不可以省略上述HTML代码中的`type="text/javascript"`。

## 字符集
如无特殊需要，所有的文件都应该采用UTF-8字符集。

# 符号
使用花括号（`{`、`}`）、等号（`=`）、运算符（`+`、`-`、`*`、`/`）两侧通常要有空格：
~~~javascript
function book() {
    var values = [1, 2, 3];
    var name = "Liu " + $lastName;
    var age = 18 * 30;
}
~~~

## 逗号
逗号（`,`）后应加入空格：
~~~javascript
var config = [1, 2, 3];
~~~

## 分号
分号（`;`）后应换行，严禁多个分号写在同一行：
~~~javascript
var name = "Liu";
var age = 18;
~~~

每个语句结束后必须加入分号（`;`），不可省略。

## 花括号
花括号（`{`）和定义函数、方法或其他语句在一行，不要单独在一行：
~~~javascript
function pp_config() {

}
~~~
禁止把第一个花括号换行成：
~~~
function pp_config() 
{
    //严禁这种写法!!!
}
~~~

# 变量
变量名使用首字母为小写的驼峰命名法，且在定义常量时需要加入`var`：
~~~javascript
var config = [1, 2, 3];
var userDataConfig = {
    "name": "Liu",
    "age": 18,
    "job": "Software Engineer"
};
~~~

# 常量
在程序中值不变的量可以做成常量，常量使用大写字母（和数字）用下划线（_）连接，并且加上前缀：
~~~javascript
window.PP_POST = "post";
window.PP_GET = "get";
~~~

应禁止不加前缀的（比如上面的`PP_`）全局常量。

# 函数
这里和类方法不同，函数使用小写的单词以下划线连接，并且加入前缀，比如：
~~~javascript
function pp_filter_param(param, filter) {
    ...
    return param;
}
~~~

参数列表后的花括号（`{`），要和参数列表在同一行，且用空格分开：
~~~javascript
function pp_lang(code) {
  ...
} 
~~~

除了框架程序外，应禁止不加前缀的函数。

多个函数之间必须用单行分隔，严禁连在一起：
~~~javascript
function fn1() {

}

function fn2() {

}
~~~

# 参数列表
无论是函数或者方法的参数定义和使用，参数名的命名都和变量命名一致，且逗号后用空格分隔：
~~~javascript
function pp_error(code, params, exit)
path.substr(0, 10)
~~~

# 类
## 类名
使用单词首字母大写的命名方法：
~~~javascript
function ActionObject(action) {

}
~~~
或者：
~~~javascript
window.ActionObject = function (action) {

};
~~~
要注意，赋值方法语句后要加入分号（`;`）。

## 成员
Javascript成员可以人为分为两种：
* 公开的 - 为其他程序提供编程接口的成员
* 私有的 - 仅在类内部使用的成员

公开成员的命名方法和变量一致，使用首字母小写的驼峰命名法：
~~~javascript
function Loader() {
    this.data = null;
    this.container = [];
}
~~~

私有的成员使用`var`，并在命名前加入下划线（`_`）：
~~~javascript
function Loader() {
    var _params = [];
}
~~~

## 类常量
可以在类中直接定义跟类相关的常量，此时的常量名称不需要加入前缀：
~~~javascript
ActionObject.POST = "post";
ActionObject.GET = "get";
~~~

## 方法
Javascript方法可以人为分为两种：
* 公开的 - 为其他程序提供编程接口的方法
* 私有的 - 仅在类内部使用的方法

公开方法的命名方法和变量一致，使用首字母小写的驼峰命名法：
~~~javascript
function Loader() {
    this.init = function () {
        this.log("init");
    };
    
    this.initLoad = function () {
        this.log("init load");
    };
    
    this.initView = function () {
        this.log("init view");
    };
}
~~~

私有的方法可以在名称前加入下划线（`_`）：
~~~javascript
function Loader() {
    this._parseData = function () {
        this.log("parse data");
    };
}
~~~

同函数一样，多个方法之间必须用单行分隔，严禁连在一起。

## that
如果在闭包中需要传递当前类实例对象的`this`，可以使用`that`来命名：
~~~javascript
this.parse = function () {
    var that = this;
    params.each(function (value) {
        that.total += value;
    });
};
~~~
注意上述代码中`that`前面必须加`var`。

# 对象
可以用对象快递地写`key-value`：
~~~javascript
var book = {
    "name": "Learn Javascript 24 Hours",
    "author": "Zhang San"
};
~~~
其中键一定要用引号（`"`）括住，冒号后面加入空格，且每一个键值对单独占用一行，最后一个键值对应值后面不得加逗号。

# 数据类型

## 字符串
字符串通常用双引号（`"`）引住：
~~~javascript
var bookName = "Learn Javascript 24 Hours";
~~~

## 数组
应使用简短的写法来书写数组，且除了首元素外的数组的每一个元素前都要加入空格：
~~~javascript
var values = [1, 3, 5, 7, 9];
~~~

如果初始化数组一行写不下，可以使用多行的方式：
~~~javascript
var ips = [
    "192.168.1.100",
    "192.168.1.101",
    "192.168.1.102",
    "192.168.1.103",
    "192.168.1.104",
    "192.168.1.105",
];
~~~

# 语句
## if
`if`和`else if`、`else`的示例如下：
~~~javascript
if (action == "GET") {
    
}
else if (action == "POST") {
    
}
else {
    
}
~~~

使用条件语句if的时候，禁止把花括号省略掉：
~~~javascript
if (action == "PUT")
    alert("这样写法很糟糕");
~~~

## 三元操作符
简单的条件判断可以考虑使用三元操作符：
~~~javascript
var status = (product["state"] == 1) ? "已上架" : "未上架";
~~~

如果在比较长的语句中使用三元操作符，需要用括号引住：
~~~javascript
var statusString = "产品：" . ((product["state"] == 1) ? "已上架" : "未上架"); 
~~~

## switch
可以使用`switch`来枚举一组值，一个良好的`switch`语句示例如下：
~~~javascript
switch(action) {
    case "READ":
        //...
        break;
    case "WRITE":
        //...
        break;
    case "DELETE":
        //...
        break;
    default:
        //...
}
~~~

使用`switch`时要注意适时加入`break`，所有`switch`都必须加上`default`处理。

当`case`中处理代码较多时（比如多于5行），应该将此代码封装成为方法：
~~~javascript
switch(action) {
    case "READ":
        this._read();
        break;
    case "WRITE":
        this._write();
        break;
    case "DELETE":
        this._delete();
        break;
    default:

}
~~~

## for

可以使用`for`来构造一个循环：
~~~javascript
for ($i = 0; $i < 100; $i ++) {
    //执行代码
}
~~~

在`for`常用的变量可以为`i`、`j`、`k`、`m`、`n`，这些变量名按顺序来优先使用：
~~~javascript
for (var i = 0; i < 100; i ++) {
    for (var j = 0; j < 10; j ++) {
        //执行代码
    }
}
~~~
通常情况下，`for`的嵌套层次不应超过两层。

还可以用`for`来遍历对象：
~~~javascript
for (var key in obj) {
    console.log("key:" + key + " value:" + obj[key]);
}
~~~

## while
可以用`while`来构造需要条件中断的循环：
~~~javascript
while (parentNode != null) {
    //执行代码
}
~~~
避免使用do-while，而是使用单独的while来代替。

## try/catch
使用`try-catch`来捕获异常：
~~~javascript
try {
    var elements = $.find("*[pp-action]");
}
catch (e) {

}
~~~

# 注释
所有类、接口、方法、常量、变量、函数、代码块等都应该有注释：
~~~javascript
/**
 * 读取Cookie
 *
 * @param string name Cookie名称
 * @param mixed defaultValue 默认值
 * @return mixed
 */
function pp_cookie(name, defaultValue) {
   
}
~~~
如同上述代码中所示，注释的描述文字要和参数等有单行的分割。

# 缩进
代码中的缩进使用Tab表示：
~~~javascript
	this.bind = function () {
		_names = arguments;
		this.change();
		return this;
	};
~~~
严禁使用2个空格的形式进行缩进。
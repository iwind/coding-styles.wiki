* [基本原则](#基本原则)
* [目录](#目录)
* [文件](#文件)
  * [引入](#引入)
* [变量](#变量)
* [常量](#常量)
* [函数](#函数)
* [参数列表](#参数列表)
* [类](#类)
 * [类名](#类名)
 * [成员](#成员)
 * [方法](#方法)
 * [self](#self)
* [对象](#对象)
* [数据类型](#数据类型)
  * [字符串](字符串)
  * [数组](#数组)
* [语句](#语句)
* [注释](#注释)
* [缩进](#缩进)

#基本原则
设计Javascript程序时有以下几个原则：
* 简单易用：无需使用过多的函数组合，即可完成工作
* 基于对象：尽可能在对象本身加入新的方法，避免过程式写法，比如`dom.find()`比`dom_find(dom)`好
* 高度兼容：时刻考虑到代码在各个浏览器中的兼容性

#目录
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

#文件
文件名采用小写文件名，多个单词之间用点（`.`）连接：
~~~
jquery.js
pp.js
pp.data.js
~~~

如上例中的`pp.`所示，不同功能的Javascript文件应该加入前缀表示分组。

##引入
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

#变量
变量名使用首字母为小写的驼峰命名法：
~~~javascript
var config = [1, 2, 3];
var userDataConfig = {
    "name":"Liu",
    "age":18,
    "job":"Software Engineer"
};
~~~

#常量
常量使用大写字母（和数字）用下划线（_）连接，并且加上前缀：
~~~javascript
window.PP_WEB = "web/js";
window.PP_LANG = "zh_cn";
~~~

应禁止不加前缀的（比如上面的`PP_`）常量。

#函数
这里和类方法不同，函数使用小写的单词以下划线连接，并且加入前缀，比如：
~~~javascript
function pp_filter_param(param, filter) {
    ...
    return param;
}
~~~

参数列表后的花括号（`{`），要和参数列表在同一行，且用空格分开：
~~~
function pp_lang(code) {
  ...
} 
~~~

除了框架程序外，应禁止不加前缀的函数。

#参数列表
无论是函数或者方法的参数定义和使用，参数名的命名都和变量命名一致，且逗号后用空格分隔：
~~~javascript
function pp_error(code, params, exit)
path.substr(0, 10)
~~~

#类
##类名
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

##成员
公开成员的命名方法和变量一致，使用首字母小写的驼峰命名法：
~~~javascript
function Loader() {
    this.data = null;
    this.container = [];
}
~~~

私有的方法使用`var`，并在命名前加入下划线（`_`）：
~~~javascript
function Loader() {
    var _params = [];
}
~~~

##方法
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

##self
如果在闭包中需要传递当前类实例对象的`this`，可以使用`self`来命名：
~~~javascript
this.parse = function () {
    var self = this;
    params.each(function (value) {
        self.total += value;
    });
};
~~~
注意上述代码中`self`前面必须加`var`。

#对象
可以用对象快递地写`key-value`：
~~~javascript
var book = {
    "name":"Learn Javascript 24 Hours",
    "author":"Zhang San"
};
~~~
其中键值一定要用引号括住，且每一个键值单独占用一行，最后一个键值对应值后面不得加逗号。

#数据类型

##字符串
字符串通常用双引号（`"`）引住：
~~~javascript
var bookName = "Learn Javascript 24 Hours";
~~~

##数组
应使用简短的写法来书写数组，且数组的每一个元素前都要加入空格：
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

#语句


#注释
#缩进
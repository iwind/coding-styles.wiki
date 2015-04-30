* [参考文档](#参考文档)
* [常用变量](#常用变量)
* [if-else](#if-else)
* [while](#while)
* [for](#for)
* [read](#read)
* [日期](#日期)
* [数组](#数组)
* [进度条](#进度条)
* [注释](#注释)
* [引用文件](#引用文件)

#参考文档
* [A Beginner's handbook](http://www.freeos.com/guides/lsst/)

#常用变量
* `$#` - 参数数量
* `$$` - 进程PID
* `$*` - 参数列表
* `$0` - 脚本文件名（包含相对路径）
* `$1`、`$2` ... 第N个参数值
* `$?` - 最近一次的错误的代码

#if-else
可以使用`if`-`else`来根据条件执行不同的命令：
~~~shell
if test $1 -gt 0
then
   echo "$1 number is positive"
else
   echo "$1 number is negative"
fi
~~~

##常用判断指令
~~~
   -d FILE
          FILE exists and is a directory
   -e FILE
          FILE exists
   -f FILE
          FILE exists and is a regular file
   -h FILE
          FILE exists and is a symbolic link (same as -L)
   -r FILE
          FILE exists and is readable
   -s FILE
          FILE exists and has a size greater than zero
   -w FILE
          FILE exists and is writable
   -x FILE
          FILE exists and is executable
   -z STRING
          the length of STRING is zero
~~~

#while
可以使用`while`循环调用：
~~~shell
while [ 1 ]
do
   printf "#"
   sleep 1
done
~~~

也可以做类似于`for`的作用，比如循环10次：
~~~shell
i=1
while [ $i -le 10 ]
do
   printf "${i}\n"
   i=`expr $i + 1`
   sleep 1
done
~~~

#for
可以使用for遍历一组数：
~~~shell
#从ls结果中读取文件名
for file in `ls`
do
   echo $file
done

#遍历数字
for number in 1 2 3
do
   echo $number
done
~~~

#read
可以使用`read`做交互式脚本程序：
~~~shell
printf "Your name:"
read name
printf "Your age:"
read age
echo "You are ${name}, age:${age}"
~~~

#日期
可以使用`date`获取日期，使用`+格式化字符串`来格式化：
~~~shell
date +"%Y-%m-%d %H:%M:%S"
~~~

支持的格式为：

| Format options        | Purpose of Option           | Output  |
| ------------- |:-------------:| -----:|
| date +%a |	Displays Weekday name in short (like Mon, Tue, Wed)  |	Thu  |
| date +%A |	Displays Weekday name in full short (like Monday, Tuesday)  |	Thursday  |
| date +%b |	Displays Month name in short (like Jan, Feb, Mar )	  | Feb  |
| date +%B |	Displays Month name in full short (like January, February)	  | February  |
| date +%d |	Displays Day of month (e.g., 01)	  | 07  |
| date +%D |	Displays Current Date; shown in MM/DD/YY	  | 02/07/13  |
| date +%F |	Displays Date; shown in YYYY-MM-DD	  | 2013-02-07  |
| date +%H |	Displays hour in (00..23) format	  | 23  |
| date +%I |	Displays hour (01..12) format	  | 11  |
| date +%j |	Displays day of year (001..366)	  | 038  |
| date +%m |	Displays month (01..12)	  | 02  |
| date +%M |	Displays minute (00..59)	  | 44  |
| date +%S |	Displays second (00..60)	  | 17  |
| date +%N |	Displays nanoseconds (000000000..999999999)	  | 573587606  |
| date +%T |	Displays time; shown as HH:MM:SS. Note: Hours in 24 Format	  | 23:44:17  |
| date +%u |	Displays day of week (1..7); 1 is Monday	  | 4  |
| date +%U |	Displays week number of year, with Sunday as first day of week (00..53)	  | 05  |
| date +%Y |	Displays full year i.e. YYYY	  | 2013  |
| date +%Z |	alphabetic time zone abbreviation (e.g., EDT)	  | IS  |

#数组
以下是一个数组的例子，其中`${#arr[@]}`表示数组的元素数量：
~~~shell
arr=(1 2 3 4 5)

for ((i = 0; i < ${#arr[@]};i ++))
do
   echo ${arr[$i]}
done
~~~

#进度条
可以使用`printf`和`\r`来在同一行显示数据：
~~~shell
for (( i = 0; i <= 100; i ++ ))
do
   printf "  ${i}%%\r"
   sleep 1
done
~~~

#注释
使用井号（`#`）对`shell`语句进行注释：
~~~shell
#
# Print all files
#
for file in `ls`
do
   echo $file
done
~~~

#引用文件
可以使用点（`.`）引用别的`Shell`文件：
~~~shell
. `pwd`/ppshell.sh
~~~
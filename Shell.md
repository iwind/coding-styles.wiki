一些技巧的脚本

#参考文档
* [A Beginner's handbook](http://www.freeos.com/guides/lsst/)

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

#read
可以使用`read`做交互式脚本程序：
~~~shell
printf "Your name:"
read name
printf "Your age:"
read age
echo "You are ${name}, age:${age}"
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
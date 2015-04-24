一些技巧的脚本

#参考文档
* [A Beginner's handbook](http://www.freeos.com/guides/lsst/)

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

#进度条
可以使用`printf`和`\r`来在同一行显示数据：
~~~shell
for (( i = 0; i <= 100; i ++ ))
do
   printf "  ${i}%%\r"
   sleep 1
done
~~~
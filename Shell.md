一些技巧的脚本

#参考文档
* [A Beginner's handbook](http://www.freeos.com/guides/lsst/)

#进度条
可以使用`printf`和`\r`来在同一行显示数据：
~~~shell
for (( i = 0; i <= 100; i ++ ))
do
   printf "  ${i}%%\r"
   sleep 1
done
~~~
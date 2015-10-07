#变量
使用各单词首字母大写的形式：
~~~
User
UserId
~~~

#可忽略变量
如果某个变量的值可以忽略，使用下划线开头：
~~~
_Status
_Other
_Msg
~~~
比如：
~~~erlang
receive 
	{Pid, _Msg} ->
		...
end
~~~
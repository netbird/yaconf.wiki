# 练习说明

------

看了很多php扩展入门的教程，感觉不动手一直在原地踏步，没想过自己以后会成为大牛，至少现在熟悉一下，积累一点知识。
来微博以来一直在用鸟哥的yaconf，看了看源码，大致的逻辑还是可以理解的。准备在源码的基础上，带着下面的问题，进行大改：

1. 在CLI模式下，一个使用了Yaconf的正在运行的程序，如何更新yaconf的内容。必须每次停止程序，重启一次么？

2. 同一台机器，是否可以根据host和port加载的配置文件？
目前仅实现在主配置目录同线上更新的同时，在测试模式下，加载一个测试目录。当用Yaconf::get Yaconf::has方法时，优先查找测试目录对应的内容，如果没有则查找祝配置目录)

------

## 增加update方法
考虑到Yaconf的运行机制是在MINIT, RINIT的时候初始化和检测更新, 而CLI程序仅限于执行一次MINIT和RINIT, 在运行时无法触发更新。 所以通过copy代码，增加了一个方法update，暴露在外部，使用者在CLI代码中执行update方法即可进行同RINIT同样的检测加载ini配置。
```php
    ...
    Yaconf::update();
    ...
```

## 测试模式
根据自己的水平，找个小目标进行改造。即上面的第二点。
```
先说下原理：在研究yaconf的源码上发现，yaconf的主要内容是两个Hashtable, 一个存文件夹里的文件信息，一个存生成的数据。
于是尝试，增加一个Hashtable，暂时叫做test_ini_containers。

在配置文件中增加两个字段istest和directory_test。
istest=1表示是测试模式。
directory_test是测试模式的配置目录，仅在istest=1时有效。
在RINIT的时候 根据istest=1,和directory_test文件夹目录去初始化test_ini_containers并且读入的内容。

在调用的时候，如果是test模式，首先查找test_ini_containers的内容，如果没有再查找ini_containers的内容。

增加RSHUTDOWN方法，在一次请求结束的时释放资源。

```
### 测试内容

yaconf config:
````
yaconf.directory='/tmp/yaconf_dir'
yaconf.check_delay=2
;test mode
yaconf.istest=1
yaconf.directory_test='/tmp/yaconf_dir_test'
````
#### INI Files
/tmp/yaconf_dir目录下 foo.ini
test.ini
````ini
abc="yaconf"
````
and bar.ini
````ini
abc="yaconf bar"
````

tmp/yaconf_dir_test目录下 foo.ini
test.ini
````ini
abc="yaconf_test"
````
````php
返回的是 tmp/yaconf_dir_test 目录的配置文件对应的内容
php -r 'var_dump(Yaconf::get("test"));'

返回的是 tmp/yaconf_dir 目录的配置文件对应的内容
php -r 'var_dump(Yaconf::get("bar"));'
````

## 余下问题
1. 时间匆匆，刚入门有许多代码还不太懂。
2. 内存管理，多线程的相关处理代码没考虑。测试用例没写，稍后抽空补上。
3. 以后改造测试文件的配置信息，准备修改成测试模式下，实现可以根据host,post 加载不通的配置文件的方式。实现一台机器，多个项目，多个配置场景生效的场合。 

***


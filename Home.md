### 练习目标
>* 在CLI模式下，一个正在运行的程序，如何更新yaconf的内容。
>* 同一台机器，是否可以根据host和port加载不通的配置文件，(目前仅实现测试模式下，加载一个测试目录)

## 添加update方法
```
(纯粹为了测试,写着玩)
yaconf的运行机制是在MINIT创建配置，在RINIT的时候更新检测配置信息。那么在CLI模式下，只执行一次RINIT怎么办。
刚入门，所以照猫画虎添加了一个update方法，纯粹练习用。
适合在没有RINIT触发更新配置的情况下，可以在代码中通过执行Yaconf::update()方法更新配置信息加载。
执行方法：Yaconf::update()
```
## 添加测试模式
```
yaconf在一台机器上只有一套配置。那么如果一台测试机同时对于多个业务方怎么办？于是本着练习的心态，在上面的代码的基础上改造，熟悉代码。
在研究yaconf的源码上发现，yaconf的主要内容是两个Hashtable, 一个存文件夹里的文件信息，一个存生成的数据。
于是尝试，增加一个Hashtable，暂时叫做test_ini_containers。
```
### 具体实现思路
1. 在yaconf的配置文件里增加项目yaconf.istest=1 （是否是测试环境 1:测试环境/测试模式）
2. 如果是测试环境，在R_INIT的时候，执行php_yaconf_create_testini(),这个方法。
3. php_yaconf_create_testini 方法主要是，用php_yaconf_get读出测试状态下，测试内容的配置信息testconf.directory，找出要加载的测试ini的目录。如果有则进行 初始化test_ini_containers，加载配置文件。

### 读取的方式
改造Yaconf::get方法，如果是测试场景YACONF_G(istest)，则优先读取test_ini_containers的内容，如果没内容则再从ini_containers查找。

### 练习
 
```php
yaconf配置文件内容
     extension = yaconf.so
     yaconf.directory='/Users/fuyuan1/work_soft/yaconf_dir'
     yaconf.check_delay=2
     yaconf.istest=1  //测试环境生效

在/Users/fuyuan1/work_soft/yaconf_dir里面添加testconf.ini文件：
内容如下：
    directory="/Users/fuyuan1/work_soft/yaconf_dir_test" 
    (测试文件目录读取)现在是简单配置，以后写成数组配置，
     暂时在扩展开发中没找到例子，所以放在了这里
    
/Users/fuyuan1/work_soft/yaconf_dir_test目录存放测试配置文件test.ini
内容如下：
abc="hello abcdefg"

```

### 回收资源
参照例子，在M_SHUTDOWN中销毁test_ini_containers，准备增加R_SHUTDOWN方法，在里面销毁从R_INIT中创建的test_ini_containers的空间。

### 余下问题
1. 时间匆匆，刚入门有许多东西还不太懂。
2. 内存管理，多线程的相关处理代码没考虑。测试用例没写，稍后抽空补上。
3. 以后改造测试文件的配置信息，准备修改成测试模式下，实现可以根据host,post 加载不通的配置文件的方式。实现一台机器，多个项目，多个配置场景生效的场合。 

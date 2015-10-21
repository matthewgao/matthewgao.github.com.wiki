Welcome to the matthewgao.github.com wiki!
##OS
softlink 和 hardlink的区别，
nslookup 如何解析一个域名
如何把程序放在后台运行
正则表达式：匹配所有小写字母和数字，匹配行首
线程和进程的区别，create thread 和fork exec区别
xmlread /home/xxx/abc/xml 2>&1
windows和linux行尾区别
pipe，unix socket

##Networking
SSL链接建立的过程
不对称加密
Apache和Nginx区别
HTTP（Encoding）

##C++
memcpy memmov区别

GDB 所有backtrace

基本类型转换用static_cast。

多态类之间的类型转换用dynamic_cast

变长数组只能是局部变量，不能是静态变量和全局变量，因为这两者的长度是编译时决定的，而变长数组的长度要到运行时才能确定。变长数组是局部变量，所以是有生命周期的，其生命周期仅在当前域内，即{}内。
变长数组使用的内存是栈内存，所以需要注意数组长度不能太大超过栈内存大小限制。linux 上可以用 ulimit -s 查看栈大小，一般为 8M.
同样适用于支持C99的C++程序

###const 函数
常成员函数不能更新对象的数据成员
不能调用该类中没有const修饰的成员函数
当类的实例为一个const object的时候只能调用const函数

~~~
const Object* obj = new Object();
obj.func(); //这里func必须为const函数 不然就不对
~~~

###string是否是有引用实现的

如果是引用实现的，在多线程条件下，可能因为要加锁所以带来性能上的影响，但是如果非引用实现，每个对象都是独立的copy则无影响。

###new operator 和 operator new
new operator 就是我们经常在用的new，他会分配地址，构造对象，这个不能重构。（等同于operator new，之后调用构造函数）
operator new 只分配内存，不构造对象，功能和malloc一样，可以重构。
placement new 在已有的空间上，构造对象

###itr++ 和 ++itr

###纯虚函数可以有实现

###size_t

size_t 解决了在不同系统32、64位系统上 strlen类型大小的问题， 32bit系统strlen返回4字节的值，而64是8字节

fork execl
fork 会复制父进程的所有资源，包括文件描述符，会建立一个全新的pid，他的文件描述符复制父进程的
execl 会开始一个全新的程序全面覆盖父进程，但是他的pid依旧是是他父进程的pid，他也会继续share父进程已经打开的文件描述符，popen实际上就是调用了这个来运行一个新的程序。execl一旦运行 execl后面的code将不会被执行了，因为已经被覆盖掉了
vfork 父子空间共享内存空间，使得由子函数调用vfork创建的子进程（架设子进程为先执行函数的进程）调用其它函数或运行其他程序后会，父进程会出现段错误，

##Python
* 闭包
* filter
* weakref
* 生成器

~~~
def singleton(cls, *args, **kw):   
    _instance = {} 
    def wrapper(): 
        if cls not in _instance:   
            _instance[cls] = cls(*args, **kw)   
        return _instance[cls]      
    return wrapper
~~~

#Procedure
* 自我介绍
* 谈论下项目
* 如何解决问题
* 最近在研究什么
* 函数式变成

##What we need
* STL Boost
* Multiple Thread
* HTTP（Encoding）
* Python Flask
* RESTFUL
* SSH
* IOS

##程序题
遍历一个vector

线程安全的singleton


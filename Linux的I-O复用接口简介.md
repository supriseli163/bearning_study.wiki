Linux的I/O复用接口包括：
    select函数接口
    poll函数接口
    epoll函数接口
    
 I/O复用是Linux中的I/O模型之一，所谓I/O复用，指的是进程预先告诉内核，使得内核一旦发现进程指定的一个或多个I/O条件就绪，就通知进程进行处理，从而不会在单个I/O上导致阻塞
在Linux中，提供了slect,poll,epoll三类接口来实现I/O复用
select函数接口：
     select中主要就是一个select函数，用于监听指定事件的发生，原型如下：
         
Java  Epoll isAvailable:  (jdk一般只支持linux平台，而不支持windows平台)
     epoll是Linux内核中的一种可扩展IO事件处理机制，很长的时间都在使用select来做事件触发，JDK6.0 以及JDk5.0 update 9支持epoll（  仅限Linux系统），对并发idle connectikon会有大幅度的性能，提升，这就是很多网络服务器引用程序的。
1，epoll-epoll的优点：
   支持一个进程打开大数目的socket描述符(FD)----默认FD_SETSIZE设置，默认值是2048,对于那些需要支持上万连接数目的IM服务器来说显然太小了。
   epoll所支持的FD上限是最大可以打开文件的数目，这个数字一般远大于2048,比如：再1GB内存的机器上大约是10W左右，具体数目可以cat /proc/sys/file_max查看，一般来说，这个数目和系统内存有很大关系。

  IO效率不随FD数目增加而线性下降
  使用mmap加速内核与用户空间的消息传递
  内核微调

http://www.88cto.com/996655/article/details/31385.html

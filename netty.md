netty: 
  netty是一个高性能，异步事件驱动的NIO框架，它提供了对tcp,udp和文件传输的支持，作为一个异步NIO框架，netty的所有io操作都是异步非阻塞的，通过future-Listener机制，用户可以方便的主动获取或者通过通知机制获得IO操作结果。
高性能的三个主题：
  1，传输：用什么样的通道将数据发送给对方，BIO,NIO或者AIO，IO模型在很大程度上决定了框架的性能。
  2，协议：采用什么样的通信协议，HTTP或者内部私有协议，协议的选择不同，性能模型也不同，相比于公有协议，内部私有协议的性能通常可以被设计的更优。
  3，线程：数据报如何读取？读取之后的解码再那个线程进行，解编码后的小心如何派发，reactor线程模型的不同，对性能的影响也非常大。


java nio提供了与标准io不同的io工作方式：
 **channel and buffers(通道和缓冲区)**：标准的io基于字节流和字符流进行操作的，而NIO是基于通道channel和缓冲区buffer进行操作，数据总是从通道读取到缓冲区中，或者从缓冲区写入d到通道中。
 **asynchronous IO（异步IO）**:java NIO可以让你异步的使用IO，例如：当线程从通道读取数据到缓冲区时，线程还是可以进行其他的事情，当户局被写入到缓冲区时，线程可以继续处理它，从缓冲区写入通道也类似。
selectors(选择器)：java NIO引入了选择器的概念，选择器用于监听多个通道的事件(比如，链接打开，数据达到)，因此，单个线程可以监听多个数据通道。

java nio由以下几个核心部分组成：
  channel
  buffers
  selectors

channel和buffer:
  channel和buffer有好几种类型，下面是java nio中的一些主要channel的实现：

      FileChannel  从文件中读写数据
      DatagramChannel 能通过UDP读写网络中的数据
      SocketChannel   能通过TCP读写网络中的数据
      ServerSocketChannel 可以监听新进来的TCP链接
            基本上，所有的IO在NIO中都从一个channel开始，channel有点像流。
            channel--------------------->buffer      数据可以从channel读到buffer
            channel<---------------------buffer      数据也可以从buffer写到channel

     


selector:
  selector允许单线程处理多个channel，java NIO的选择器允许一个单独的线程来监视多个输入通道，可以注册多个通道使用一个选择器，然后使用一个单独的线程来“选择”通道，这些通道已经有可以处理的输入，或者选择已准备写入的通道。这种机制，可以使得一个单独的线程很容易来管理多个通道。


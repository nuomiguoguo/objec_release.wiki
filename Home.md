最近项目碰到崩溃信息： object_release的问题，而是对这个问题展开了调查，重新梳理了对内存管理的知识，以及崩溃信息追踪的方法总结。

崩溃exmaple：
1.崩溃，原因是多线程访问了self的set方法，没加锁的情况下会多次释放产生崩溃
    dispatch_queue_t queue = dispatch_get_global_queue(0, 0);
    for (int i = 0; i < 1000; i++) {
        dispatch_async(queue, ^{
            self.name = [NSString stringWithFormat:@"abcdefghijk"];
        });
    }

一：内存管理

1.内存存储区域 基本 的认识

栈区：局部基本类型的变量。

堆区：alloc，new等分配的内存区域

全局（静态）区：static，全局变量

常量区：“123”

代码区：二进制代码

注意：taggedpoint类型，arm64之后的优化。

example：

NSString *str = [NSString withFormat:@"abc_112_efg_himnnbb"];
//@"abc_112_efg_himnnbb"存储在堆区。str存储在栈区，存储了@"abc_112_efg_himnnbb"内存地址

NSString *str1 = [NSString withFormat:@"abc"];
//@"abc"存储在栈区，是个taggedpoint类型。str1存储在栈区，存储了@"abc"内存地址。

2.对象的dealloc过程。重新认识实例对象，类对象，元类对象

NSperson * person = [NSPerson alloc] init];

//person实例对象

//Class c1 =[person class] 或者 Class c1 = [NSPerson class] //person->isa 类对象 单例，只会出现一个类对象

//c1->isa 元类

objec_rootdealloc方法

三个关键：1.析构函数，释放成员变量 2.解除关联属性 3.将weak的散列表指向nil
 
3.setter方法和getter方法在mrc下的实现

- （void）setName:(Nsstring *)name
{
    if(_name != name)
  {
      [_name release];
       [name retain];
       _name = name;
  }
}
二：崩溃信息如何有效追踪
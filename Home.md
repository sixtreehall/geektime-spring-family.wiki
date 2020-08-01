Welcome to the geektime-spring-family wiki!
Redis是一个开源的,基于内存的数据结构存储器,可以用作数据库,缓存和消息中间件.
那用什么Map呢?HashMap,TreeMap这些都线程不安全,那就用HashTable或者ConcurrentHashMap好了.
不管你用什么样的Map,它的背后都是key-value的Hash表结构,目的就是为了实现O(1)复杂度的查找算法,
Redis也是这样实现的,另一个常用的缓存框架Memcached也是.
Hash表的数据结构是怎样的呢/?相信很多人都知道,这里简单图:
![](https://pic2.zhimg.com/80/v2-84e2b36df3700de8417fa052b3ac19b8_720w.jpg)
简单说,Hash表就是一个数组,而这个数组的元素,是一个链表.
为什么元素是链表?理论上,如果我们的数组可以做成无限大,那么每来一个key,我们都可以把它放到一个新的位置.
但是这样很明显不可行,数组越大,占用的内存就越大.
所以我们需要限制数组的大小,假设是16,那么计算出key的hash值后,对16取模.得出一个0~15的数,然后放到数组对应的位置上去.

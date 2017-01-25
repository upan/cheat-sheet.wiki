#Redis

## Redis集群

## Redis监控&分析

### redis-faina
redis-faina 是通过Redis的MONITOR命令来实现的，通过对在Redis上执行的query进行监控，统计出一段时间的query特性。
详细介绍[Redis的query分析小工具 redis-faina](http://www.open-open.com/lib/view/open1337300359760.html)

## Redis 其他

## 支持Redis协议的缓存

- [ssdb](http://ssdb.io/zh_cn/)，[project](https://github.com/ideawu/ssdb),一个高性能的支持丰富数据结构的 NoSQL 数据库, 用于替代 Redis.八卦，作者目前是懒投资联合创始人。
- [LedisDB](https://github.com/siddontang/ledisdb)，是一个参考ssdb，采用Go实现，底层基于leveldb，类似Redis的高性能nosql数据库，提供了kv，list，hash以及zset数据结构的支持。 [官方介绍](http://blog.csdn.net/siddontang/article/details/25490903)
# 多表路由配置

针对日志导入ODPS表的过程中，不同数据导入到不同表的业务需求，本文给出一个简单的示例说明利用ODPS sink配合Flume selector实现多表路由的配置。

这里日志的格式如下(每行为一条记录，字段之间tab分隔):

```
# test_multi.log
HANGZHOU    logs    line1
BEIJING     logs    line2
```

需要将第一个字段为*HANGZHOU*的记录导入到ODPS表**hub_table_multi_hz**中，将第一个字段为*BEIJING*的记录导入到ODPS表**hub_table_multi_bj**中。两张表的建表语句如下:

```
CREATE TABLE hub_table_multi_hz (col2 STRING, col3 STRING)
	INTO 1 SHARDS
	HUBLIFECYLE 1;
CREATE TABLE hub_table_multi_bj (col2 STRING, col3 STRING)
	INTO 1 SHARDS
	HUBLIFECYLE 1;
```

## 总体思路

实现多表路由的总体思路如下：

- 利用Flume interceptor的regex_extractor把第一个字段的内容写入到event header中
- 配置Flume selector，使其按照event header中存储的值把event发送到不同的channel中
- 为每个channel各配置一个ODPS sink，把数据导入到相应的ODPS表中。

## Interceptor与Selector配置示例


对于本文给出的实例，interceptro和selector配置如下:

```
a1.sources.r1.interceptors = i1
a1.sources.r1.interceptors.i1.type = regex_extractor
a1.sources.r1.interceptors.i1.regex = ^(?:\\n)?([a-zA-Z]+)
a1.sources.r1.interceptors.i1.serializers = s1
a1.sources.r1.interceptors.i1.serializers.s1.name = city
a1.sources.r1.selector.type = multiplexing
a1.sources.r1.selector.header = city
a1.sources.r1.selector.mapping.HANGZHOU = c1
a1.sources.r1.selector.mapping.BEIJING = c2
```

## ODPS sink配置示例

配置两个sink，分别发送数据到相应的ODPS表中:

```
a1.sinks.k1.type = com.aliyun.odps.flume.sink.OdpsSink
a1.sinks.k1.accessID = 0igyuesbt95xsg1dgb034m4t
a1.sinks.k1.accessKey = BCbR2dkMbl+5qP3ZFNKwFSiyEBM=
a1.sinks.k1.odps.endPoint = http://service.odps.aliyun.com/api
a1.sinks.k1.odps.datahub.endPoint = http://dh.odps.aliyun.com
a1.sinks.k1.odps.project = odpstest
a1.sinks.k1.odps.table = hub_table_hz
a1.sinks.k1.batchSize = 100
a1.sinks.k1.serializer = DELIMITED
a1.sinks.k1.serializer.delimiter = "\t"
a1.sinks.k1.serializer.fieldnames = ,col2,col3
a1.sinks.k1.serializer.charset = UTF-8
a1.sinks.k1.shard.number = 1
a1.sinks.k1.shard.maxTimeOut = 60
a1.sinks.k1.autoCreatePartition = true

a1.sinks.k2.type = com.aliyun.odps.flume.sink.OdpsSink
a1.sinks.k2.accessID = 0igyuesbt95xsg1dgb034m4t
a1.sinks.k2.accessKey = BCbR2dkMbl+5qP3ZFNKwFSiyEBM=
a1.sinks.k2.odps.endPoint = http://service.odps.aliyun.com/api
a1.sinks.k2.odps.datahub.endPoint = http://dh.odps.aliyun.com
a1.sinks.k2.odps.project = odpstest
a1.sinks.k2.odps.table = hub_table_bj
a1.sinks.k2.batchSize = 100
a1.sinks.k2.serializer = DELIMITED
a1.sinks.k2.serializer.delimiter = "\t"
a1.sinks.k2.serializer.fieldnames = ,col2,col3
a1.sinks.k2.serializer.charset = UTF-8
a1.sinks.k2.shard.number = 1
a1.sinks.k2.shard.maxTimeOut = 60
a1.sinks.k2.autoCreatePartition = true
```

## 注意Channel和Sink在配置后要绑定

配置两个channel:

```
a1.channels.c1.type = memory
a1.channels.c1.capacity = 1000
a1.channels.c1.transactionCapacity = 1000

a1.channels.c2.type = memory
a1.channels.c2.capacity = 1000
a1.channels.c2.transactionCapacity = 1000
```

注意要在配置文件中把Agent、Channel和Sink绑定起来:

```
a1.sources = r1
a1.sinks = k1 k2
a1.channels = c1 c2

a1.sources.r1.channels = c1 c2
a1.sinks.k1.channel = c1
a1.sinks.k2.channel = c2
```

## 启动Flume

配置完成后，启动Flume并指定agent的名称和配置文件路径，添加**-Dflume.root.logger=INFO,console**选项可以将日志实时输出到控制台。

```
$ cd {YOUR_FLUME_DIRECTORY}
$ bin/flume-ng agent -n a1 -c conf -f conf/odps_multi.conf -Dflume.root.logger=INFO,console
```
写入成功，显示日志如下：

```
...
Write success. Sink: k1, Event count: 1
Write success. Sink: k2, Event count: 1
...
```

执行查询语句：

```
select * from hub_table_multi_hz;
```

结果如下：

```
+------+------+
| col2 | col3 |
+------+------+
| logs | line1 |
+------+------+
```

执行查询语句:

```
select * from hub_table_multi_bj;
```

结果如下:

```
+------+------+
| col2 | col3 |
+------+------+
| logs | line2 |
+------+------+
```
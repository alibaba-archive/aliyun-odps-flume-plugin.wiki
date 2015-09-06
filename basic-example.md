# 简单示例

Flume的原理、架构，以及核心组件的介绍请参考 [Flume-ng的原理和使用](http://blog.javachen.com/2014/07/22/flume-ng.html)。本文将构建一个使用ODPS Sink的Flume实例，对日志文件中的结构化数据进行解析，并上传到ODPS表中。

需要上传的日志文件格式如下（每行为一条记录，字段之间逗号分隔）:

```
# test_basic.log
some,log,line1
some,log,line2
...
```
下面将创建Datahub表，并把每行日志的第一列和第三列作为一条记录写入表中，上传分区指定为`20150814`。

### 创建ODPS Datahub表

建表语句示例如下：

```
CREATE TABLE hub_table_basic (col1 STRING, col2 STRING) 
	PARTITIONED BY (pt STRING)
	INTO 1 SHARDS
	HUBLIFECYCLE 1;
```
### Flume配置文件

在Flume安装目录的**conf/**文件夹下创建名为**odps_basic.conf**的文件，并输入内容如下：

```
# A single-node Flume configuration for ODPS
# Name the components on this agent
a1.sources = r1
a1.sinks = k1
a1.channels = c1

# Describe/configure the source
a1.sources.r1.type = exec
a1.sources.r1.command = cat {YOUR_LOG_DIRECTORY}/test_basic.log

# Describe the sink
a1.sinks.k1.type = com.aliyun.odps.flume.sink.OdpsSink
a1.sinks.k1.accessID = {YOUR_ALIYUN_ODPS_ACCESS_ID}
a1.sinks.k1.accessKey = {YOUR_ALIYUN_ODPS_ACCESS_KEY}
a1.sinks.k1.odps.endPoint = http://service.odps.aliyun.com/api
a1.sinks.k1.odps.datahub.endPoint = http://dh.odps.aliyun.com
a1.sinks.k1.odps.project = testproj
a1.sinks.k1.odps.table = hub_table_basic
a1.sinks.k1.odps.partition = 20150814
a1.sinks.k1.batchSize = 100
a1.sinks.k1.serializer = DELIMITED
a1.sinks.k1.serializer.delimiter = ,
a1.sinks.k1.serializer.fieldnames = col1,,col2
a1.sinks.k1.serializer.charset = UTF-8
a1.sinks.k1.shard.number = 1
a1.sinks.k1.shard.maxTimeOut = 60
a1.sinks.k1.autoCreatePartition = true

# Use a channel which buffers events in memory
a1.channels.c1.type = memory
a1.channels.c1.capacity = 1000
a1.channels.c1.transactionCapacity = 1000

# Bind the source and sink to the channel
a1.sources.r1.channels = c1
a1.sinks.k1.channel = c1
```

这里serializer配置指定了以逗号分隔的形式将输入源解析成三个字段，并忽略第二个字段。

### 启动Flume

配置完成后，启动Flume并指定agent的名称和配置文件路径，添加**-Dflume.root.logger=INFO,console**选项可以将日志实时输出到控制台。

```
$ cd {YOUR_FLUME_DIRECTORY}
$ bin/flume-ng agent -n a1 -c conf -f conf/odps_basic.conf -Dflume.root.logger=INFO,console
```
写入成功，显示日志如下：

```
...
Write success. Event count: 2
...
```

执行查询语句：

```
select * from hub_table_basic;
```

结果如下：

```
+------+------+----+
| col1 | col2 | pt |
+------+------+----+
| some | line1 | 20150814 |
| some | line2 | 20150814 |
+------+------+----+
```

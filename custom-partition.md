# 分区表通过Event Header自定义分区

本文将通过一个简单示例演示partition的几种配置方法。

插件支持的方法包括以下三种：

- **手动指定**： 指定后数据直接导入指定的分区。
- **获取指定字段**：从Event header中获取配置字段相应的值，作为分区名。
- **通过时间字段替换**：从Event header中获取timestamp字段，并通过配置的escape sequence进行替换。

待上传日志文件格式如下(每行为一条记录，字段之间tab分隔):

```
# test_par.log
HANGZHOU    2015-08-16 15:33:20,613    logs    line1
BEIJING     2015-08-16 15:33:22,265    logs    line2
```

要导入的Datahub表的建表语句如下：

```
CREATE TABLE hub_table_par (col3 STRING, col4 STRING)
	PARTITIONED BY (pt STRING, district STRING, dt STRING)
	INTO 1 SHARDS
	HUBLIFECYCLE 1;
```

下面将演示如何将以上日志文件导入Datahub表中。其中分区字段**pt**直接指定为`p1`；分区字段**district**指定为每条记录的第一个字段；从每条记录的第二个字段中解析出timestamp，并以`%y-%m-%d-%H-%M`的格式输出得到分区字段**dt** (Escape sequences的详细说明请参考[sink parameter](http://gitlab.alibaba-inc.com/tianli.tl/aliyun-odps-flume-plugin/wikis/sink-parameter)的介绍)。

## 向Event header中添加分区信息

为了让ODPS sink能够灵活的指定分区的值，需要首先为Flume Source配置interceptor。本文利用Flume提供的regex_extractor从source中获取分区信息并将第一个字段解析成**city**，时间字段转换成**timestamp**，然后写入Event header中。配置示例如下:

```
a1.sources.r1.interceptors = i1
a1.sources.r1.interceptors.i1.type = regex_extractor
a1.sources.r1.interceptors.i1.regex = ^(?:\\n)?([a-zA-Z]+)\\t(\\d\\d\\d\\d-\\d\\d-\\d\\d\\s\\d\\d:\\d\\d)
a1.sources.r1.interceptors.i1.serializers = s1 s2
a1.sources.r1.interceptors.i1.serializers.s1.name = city
a1.sources.r1.interceptors.i1.serializers.s2.name = timestamp
a1.sources.r1.interceptors.i1.serializers.s2.type = org.apache.flume.interceptor.RegexExtractorInterceptorMillisSerializer
a1.sources.r1.interceptors.i1.serializers.s2.pattern = yyyy-MM-dd HH:mm
```

按照上述配置，Flume的每个event header中均会记录相应的**city**和**timestamp**的值。

## 配置分区字段

将ODPS sink的参数配置如下，此时sink会从Event header中获取**city**的值作为第二个分区字段的值，并自动解析**timestamp**到指定的格式作为第三个分区字段的值。

```
a1.sinks.k1.type = com.aliyun.odps.flume.sink.OdpsSink
a1.sinks.k1.accessID = {YOUR_ALIYUN_ODPS_ACCESS_ID}
a1.sinks.k1.accessKey = {YOUR_ALIYUN_ODPS_ACCESS_KEY}
a1.sinks.k1.odps.endPoint = http://service.odps.aliyun.com/api
a1.sinks.k1.odps.datahub.endPoint = http://dh.odps.aliyun.com
a1.sinks.k1.odps.project = testproj
a1.sinks.k1.odps.table = hub_table_par
a1.sinks.k1.odps.partition = p1,%{city},%y-%m-%d-%H-%M
a1.sinks.k1.batchSize = 100
a1.sinks.k1.serializer = DELIMITED
a1.sinks.k1.serializer.delimiter = "\t"
a1.sinks.k1.serializer.fieldnames = ,,col3,col4
a1.sinks.k1.serializer.charset = UTF-8
a1.sinks.k1.shard.number = 1
a1.sinks.k1.shard.maxTimeOut = 60
a1.sinks.k1.autoCreatePartition = true
```

## 启动Flume

配置完成后，启动Flume并指定agent的名称和配置文件路径，添加**-Dflume.root.logger=INFO,console**选项可以将日志实时输出到控制台。

```
$ cd {YOUR_FLUME_DIRECTORY}
$ bin/flume-ng agent -n a1 -c conf -f conf/odps_par.conf -Dflume.root.logger=INFO,console
```
写入成功，显示日志如下：

```
...
Write success. Event count: 2
...
```

执行查询语句：

```
select * from hub_table_par;
```

结果如下：

```
+------+------+----+----------+----+
| col3 | col4 | pt | district | dt |
+------+------+----+----------+----+
| logs | line2 | p1 | BEIJING  | 15-08-16-15-35 |
| logs | line1 | p1 | HANGZHOU | 15-08-16-15-33 |
+------+------+----+----------+----+
```
## Quick Start
---

### Requirements

To get started using this plugin, you will need two things:

1. Java 6 or later (Java 7 recommended)
2. Flume-NG 1.x (*[Home Page](https://flume.apache.org/index.html)*)

### Download and Deploy

- Download the package and unzip ([Link](https://github.com/aliyun/aliyun-odps-flume-plugin/archive/master.zip)).
- Move the folder **odps_sink** to the plugin directory of Flume (i.e., **{YOUR_FLUME_INSTALLATION}/plugin.d/**):

```
$ mkdir {YOUR_FLUME_INSTALLATION}/plugins.d
$ mv odps_sink/ {YOUR_FLUME_INSTALLATION}/plugins.d/
```

Optionally, you can check if the plugin is already in the directory:

```
$ ls {YOUR_FLUME_DIRECTORY}/plugins.d
odps_sink
```

### Use the Sink in Flume

The ODPS sink should be available for Flume now. You can use this sink by set the type of the Flume sink to **com.aliyun.odps.flume.sink.OdpsSink**. Details about the configure paramters of the ODPS sink are listed in [Sink Parameters](sink-parameter).

## ODPS Sink Parameters
---

- [Sink Parameters](sink-parameter)

## Tutorials
---

- [Basic Example](basic-example)
- [Custom Partition Values with Event Header](custom-partition)
- [Multiplexing the Flow](multiplexing)

## Useful Links

[Flume User Guide](https://flume.apache.org/FlumeUserGuide.html)
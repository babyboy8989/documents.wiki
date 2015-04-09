# 概述
**Flume是一个高可靠、高可用的分布式日志收集系统，对海量的日志进行收集、聚合和传输。Flume支持在日志系统中定制各类数据发送方，同时提供对数据进行简单处理，并写入到各种数据接收方的能力。**
* Flume起源于cloudera，目前是Apache基金会的顶级项目之一。
* Flume有两个并行版本：Flume-0.9.X版本统称为Flume-og；Flume-1.X版本统称为Flume-ng。
* Flume使用Java编写，需要运行在Java1.6或更高版本之上，建议使用Java1.7。

# 架构
## 数据流
**Flume的核心是把数据从数据源收集起来，再送到目的地。为了保证输送一定成功，在送到目的地之前，会先缓存数据，待数据真正到达目的地后，删除自己缓存的数据。**
![Flume数据流流向示意图](https://github.com/babyboy8989/documents/blob/master/images/flume-flow.png)
## 核心概念
# 常见组件介绍
# 软件部署使用
# 插件开发
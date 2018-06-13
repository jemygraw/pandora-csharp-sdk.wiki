欢迎使用 Pandora C# SDK

## 主要功能如下：

* [少量数据的顺序上传](wiki/少量数据的顺序上传)
* [批量数据的常用上传模式](wiki/批量数据的常用上传模式)
* [时序数据库的数据查询](时序数据库的数据查询)

## 基本背景：

Pandora 大数据平台的打点是通过 HTTP 接口来进行的。API 是以POST的方式将数据发送上去。POST BODY 支持多行数据批量进行发送，这批数据的总大小，即POST BODY的大小不能超过 2MB，这个是批量上传的最大值。超过这个值服务端会返回 Entity Too Large（413）的错误，导致这批数据上传失败。

在 C# 中，我们使用 Point 来代表一行数据，Point 是由 Field 构成的，Field是字段，其结果包括字段名，字段类型，字段的值。Field的数据类型支持 date，string，float，long，boolean，jsonstring 等几种方式。对应 C# 中即支持 Int16，Int32，Int64，Uint16，Uint32，Uint64，float，double，bool，List，Dictionary，DateTime几种类型。这几种类型的支持都在 SDK 内部封装好了。

单个Point的数据长度最大为 1MB。举个例子，如果在 Pandora 里面定义了 Workflow 中数据源的方式如下：

|字段名|字段类型|
|------|-------|
|timestamp|date|
|sensor|string|
|length|long|
|value|float|
|working|boolean|
|alias|jsonstring|

那么其中一些 Point 的样例数据如下：

```
timestamp=2018-06-13T11:42:52.947+08:00	sensor=sensor1	length=931	value=931.530936589246	working=False	alias=["big","fast"]
timestamp=2018-06-13T11:42:52.947+08:00	sensor=sensor2	length=321	value=321.900416315487	working=False	alias=["big","fast"]
timestamp=2018-06-13T11:42:52.947+08:00	sensor=sensor3	length=321	value=321.900416315487	working=False	alias=["big","fast"]
timestamp=2018-06-13T11:42:52.947+08:00	sensor=sensor4	length=321	value=321.900416315487	working=False	alias=["big","fast"]
timestamp=2018-06-13T11:42:52.947+08:00	sensor=sensor5	length=321	value=321.900416315487	working=False	alias=["big","fast"]
```
每个 Point 的数据都是一行，每行用 `\n` 分隔，每个字段格式为 `key=value`，字段和字段之间用 `\t` 分隔，单行数据的大小不可以超过 1MB。不过这些内容都是 SDK 封装好的。直接通过方法调用即可，这里讲解是方便深入了解。
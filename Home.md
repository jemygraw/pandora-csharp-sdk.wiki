欢迎使用 Pandora C# SDK

## 主要功能如下：

* [少量数据的顺序上传]()
* [批量数据的常用上传模式]()
* [时序数据库的数据查询]()

## 基本背景：

Pandora 大数据平台的打点是通过 HTTP 接口来进行的。API 是以POST的方式将数据发送上去。POST BODY 支持多行数据批量进行发送，这批数据的总大小，即POST BODY的大小不能超过 2MB，这个是批量上传的最大值。超过这个值服务端会返回 Entity Too Large（413）的错误，导致这批数据上传失败。

在 C# 中，我们使用 Point 来代表一行数据，Point 是由 Field 构成的，Field是字段，其结果包括字段名，字段类型，字段的值。Field的数据类型支持 date，string，float，long，boolean，jsonstring 等几种方式。对应 C# 中即支持 Int16，Int32，Int64，Uint16，Uint32，Uint64，float，double，bool，List，Dictionary，DateTime几种类型。这几种类型的支持都在 SDK 内部封装好了。
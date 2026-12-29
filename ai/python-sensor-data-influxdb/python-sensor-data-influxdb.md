<!--
title: 在Python中存储与查询传感器数据（无需自建数据库）
cover: https://cdn.thenewstack.io/media/2026/12/ea418e1f-getty-images-kknwenggw6k-unsplash-1024x576.jpg
summary: 本文介绍了如何使用Python配合托管的时序数据库InfluxDB 3 Cloud，轻松实现传感器数据的写入、存储与SQL查询，无需繁琐的服务器配置。
-->

本文介绍了如何使用Python配合托管的时序数据库InfluxDB 3 Cloud，轻松实现传感器数据的写入、存储与SQL查询，无需繁琐的服务器配置。

> 译自：[Before you start](https://thenewstack.io/python-sensor-data-influxdb/)
> 
> 作者：Charles Mahler

**用 Python 读取传感器数据只需几行代码**，但弄清楚把这些读数存放在哪里才是更困难的部分。CSV 文件管用，直到你想获取每个房间过去一小时的平均值，或者直到第二个设备开始向它写入数据。数据库可以解决这个问题，但现在你得运行服务器、规划存储并安排升级。

> “用 Python 读取传感器数据只需几行代码，但弄清楚把这些读数存放在哪里才是更困难的部分。”

一个[托管的时序数据库](https://thenewstack.io/influxdb-3-cloud-azure/)能帮你省去这些麻烦。在本教程中，你将使用 Python 写入一小时的模拟传感器读数，并通过 SQL 对其进行查询。示例使用的是提供免费试用的 [InfluxDB 3 Cloud](https://www.influxdata.com/products/influxdb3-cloud/)。你将完成以下操作：

1. 注册 InfluxDB 3 Cloud 试用版并找到你的实例。
2. 安装 `influxdb3` 命令行工具（CLI）并登录。
3. 为你的应用程序创建一个数据库和一个 Token。
4. 使用 InfluxDB 3 Python 客户端库写入和查询传感器数据。

## 开始之前

本教程需要准备三样东西：

* 用于 InfluxData 账户的电子邮箱地址。你将使用该账户登录管理后台（Admin UI）和 CLI。
* 用于执行 CLI 步骤的 macOS 或 Linux 终端。大多数设置步骤也可以通过管理后台（Admin UI）完成。
* 用于客户端库的 Python 3.10 或更高版本。Python 3.11 或更高版本可提供最佳性能。

## 创建你的 InfluxDB 3 Cloud 试用版

前往 [InfluxDB 3 Cloud 注册页面](https://www.influxdata.com/influxdb3-cloud-signup/)并填写表单。InfluxData 会发送一封确认邮件。点击邮件中的链接以确认你的账户。试用期从你首次登录起长达 30 天，或者直到用完 2,500 个额度（以先到者为准）。

### 登录并查找你的实例 URL

管理后台位于 [console.influxdata.com](http://console.influxdata.com)，你可以在这里管理你的实例。要将 CLI 和你的应用程序连接到 InfluxDB 3 Cloud 实例，你需要它的实例 URL。获取方法如下：

1. 前往 [console.influxdata.com](https://console.influxdata.com/) 并使用你的 InfluxData 账户登录。
2. 选择你的实例，然后在导航中选择 **Overview**（概览）。
3. 在 **Instance Details**（实例详情）卡片中，复制 **Instance URL**。它看起来像 `https://<instance-id>.enterprise.influxdb.io.`。

如果你的实例尚未出现，说明它仍在配置中。请查看注册邮件以了解后续步骤。

![InfluxDB Cloud 概览页面，显示试用实例的状态、区域和部署详情。](https://cdn.thenewstack.io/media/2026/12/b539e0ec-image1-1024x489.png)

### 安装 influxdb3 CLI

CLI 包含在 InfluxDB 3 Enterprise 下载包中。由于 InfluxData 运行服务器端，你只需将其用作客户端。在 macOS 或 Linux 上，运行：

```

curl -O https://www.influxdata.com/d/install_influxdb3.sh \
  && sh install_influxdb3.sh enterprise --version 3.12.3

```

当安装程序询问安装类型时，选择 Simple Download（简单下载）。跳过提示启动服务器的选项。

### 连接并登录

将 CLI 指向你之前复制的实例 URL：

```

export INFLUXDB3_HOST_URL=https://<instance-id>.enterprise.influxdb.io

```

然后使用你的 InfluxData 账户登录：

```

influxdb3 auth login --oauth

```

CLI 会打印出一个 URL 和一个一次性验证码。打开该 URL，输入验证码并批准请求。CLI 会保存你的会话以供后续命令使用。

检查它是否生效：

你应该会看到一个包含 `_internal` 的数据库表格。如果登录失败并出现 JSON 解析错误，你可能设置的是控制台地址，而不是实例 URL。

### 创建数据库

数据库中包含[时序数据](https://www.influxdata.com/learn/what-is-time-series-data-and-analysis/)表。每个数据库都有一个保留期，用于控制数据在被删除前保留多长时间；如果未设置保留策略，数据将无限期存储。对于试用账户，数据将在试用期结束后保留 15 天。

创建一个保留期为 30 天的数据库：

```

influxdb3 create database --retention-period 30d get-started

```

在管理后台（Admin UI）中，同样的操作位于 **Databases** 下。

![InfluxDB 创建数据库弹窗，设置 30 天自动数据保留期。](https://cdn.thenewstack.io/media/2026/12/447f5aa3-image4-1024x559.png)

### 创建数据库 Token

你的登录凭证专属于你。应用程序应该使用数据库 Token，该 Token 只能读取或写入你选择的数据库，且无法更改实例。管理后台将这些称为*“资源 Token（Resource Tokens）”*。

```

influxdb3 create token \
  --permission "db:get-started:read,write" \
  --name "get-started-python"

```

该命令会打印出一个以 `apiv3_` 开头的 Token。**它只会显示一次。** 如果你弄丢了它，将其删除并创建一个新的即可。

在管理后台中，转到 **Tokens**，点击“Create New”按钮并选择“Resource Token”。选择你的数据库，然后勾选 **Read**（读取）和 **Write**（写入）。

![InfluxDB 创建资源 Token 对话框，配置读写权限和过期日期。](https://cdn.thenewstack.io/media/2026/12/9ead569c-image3-1024x526.png)

## 使用 Python 写入和查询数据

有了数据库和 Token 后，你就可以从代码进行连接了。[InfluxDB 3 Python 客户端库](https://github.com/InfluxCommunity/influxdb3-python)通过 HTTP 或 gRPC 进行写入，通过 Apache Arrow Flight 进行查询，从而双向处理数据。查询结果以 Arrow 表的形式返回，可直接转换为 pandas 或 Polars 数据框（dataframes）。

### 设置 Python 项目

创建一个虚拟环境并安装客户端库和 pandas：

```

python3 -m venv .venv
source .venv/bin/activate
pip install influxdb3-python pandas

```

将连接详情存储在环境变量中，这样 Token 就不会暴露在你的代码中：

```

export INFLUX_HOST=https://<instance-id>.enterprise.influxdb.io
export INFLUX_DATABASE=get-started
read -s INFLUX_TOKEN && export INFLUX_TOKEN   # 粘贴从“创建数据库 Token”获取的 Token，然后按回车

```

> “这些名称刻意与 CLI 的不同。如果你设置了 INFLUXDB3\_AUTH\_TOKEN，CLI 将使用该 Token 而不是你的登录凭证，管理命令将开始出现 403 错误。”

这些名称刻意与 CLI 的不同。如果你设置了 `INFLUXDB3_AUTH_TOKEN`，CLI 将使用该 Token 而不是你的登录凭证，管理命令将开始出现 403 错误。

### 写入数据

此脚本模拟了三个房间一小时内的读数，每个房间每分钟一条。每个读数都是一个 `Point`（数据点）：表名（`home`）、标识来源的标签（`room`）、保存数值的字段（`temp` 和 `hum`）以及时间戳。

```

# write_data.py
import os
import random
from datetime import datetime, timedelta, timezone

from influxdb_client_3 import InfluxDBClient3, Point

client = InfluxDBClient3(
    host=os.environ["INFLUX_HOST"],
    token=os.environ["INFLUX_TOKEN"],
    database=os.environ["INFLUX_DATABASE"],
)

rooms = ["Kitchen", "Living Room", "Office"]
now = datetime.now(timezone.utc)
points = []

# 过去一小时内，每个房间每分钟一条读数
for minutes_ago in range(60):
    ts = now - timedelta(minutes=minutes_ago)
    for room in rooms:
        points.append(
            Point("home")
            .tag("room", room)
            .field("temp", round(random.uniform(19.5, 23.5), 1))
            .field("hum", round(random.uniform(30.0, 45.0), 1))
            .time(ts)
        )

client.write(points)
print(f"Wrote {len(points)} points")
client.close()

```

运行它：

客户端将每个 `Point` 转换为行协议（InfluxDB 摄取的文本格式），并在一个请求中发送所有 180 个数据点。你不需要提前创建 `home` 表。InfluxDB 会在首次写入时连同其标签和字段列一起创建它。

### 查询数据

InfluxDB 3 支持 SQL。`query_dataframe()` 运行查询并返回一个 pandas DataFrame。如果你喜欢 Polars，可以传入 `frame_type="polars"`。

```

# query_data.py
import os

from influxdb_client_3 import InfluxDBClient3

client = InfluxDBClient3(
    host=os.environ["INFLUX_HOST"],
    token=os.environ["INFLUX_TOKEN"],
    database=os.environ["INFLUX_DATABASE"],
)

# 过去一小时内每个房间的平均温度和湿度
summary = client.query_dataframe("""
    SELECT room,
           ROUND(AVG(temp), 2) AS avg_temp,
           ROUND(AVG(hum), 2)  AS avg_hum,
           COUNT(*)            AS readings
    FROM home
    WHERE time >= now() - INTERVAL '1 hour'
    GROUP BY room
    ORDER BY room
""")
print(summary)

# 单个房间的 15 分钟平均值，准备绘图
trend = client.query_dataframe("""
    SELECT date_bin(INTERVAL '15 minutes', time) AS window,
           ROUND(AVG(temp), 2) AS avg_temp
    FROM home
    WHERE room = 'Kitchen' AND time >= now() - INTERVAL '1 hour'
    GROUP BY window
    ORDER BY window
""")
print(trend)
client.close()

```

第一个查询汇总了每个房间的数据。第二个查询使用 `date_bin()` 将读数分组到 15 分钟的时间窗口中，这是在 SQL 中对时序数据进行降采样的标准方法。时间窗口与时钟对齐（:00、:15、:30、:45），因此一小时的范围通常跨越五个窗口，两端各有一个不完整的部分。两者都对 `time` 进行过滤，InfluxDB 利用它来跳过不需要读取的数据。随着数据增长，请在查询中保留时间过滤器。

如果查询在写入后立即返回空结果，请等待几秒钟再运行一次。新的写入可能需要一点时间才能被查询到。

你还可以在管理后台（Admin UI）的查询视图中查看数据，或者从 CLI 运行相同的 SQL：`influxdb3 query --database get-started "SELECT * FROM home LIMIT 5"`。

![InfluxDB SQL 查询编辑器，显示五行温度和湿度结果。](https://cdn.thenewstack.io/media/2026/12/e93a04d9-image2-1024x521.png)

## 接下来可以尝试什么

你现在拥有了一个可运行的实例以及一套导入和导出数据的模式。以下是基于此构建的六个项目。

### 用 Telegraf 收集真实指标

[Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) 是 InfluxData 的[开源收集智能体](https://thenewstack.io/the-power-of-tig-stack-mastering-time-series-data-management/)，具有适用于系统指标、MQTT、Kafka、数据库和数百种其他来源的输入插件。将它的 InfluxDB 输出指向你的实例 URL 和数据库 Token，你就可以在几分钟内让实时数据流动起来。

### 从文件加载历史数据

客户端的 `write_file()` 可以导入 CSV、JSON、Parquet、Feather 和 ORC 文件，而 `write_dataframe()` 可以直接创建 pandas 或 Polars DataFrame。对于大型导入，开启带 `WriteOptions` 的批处理功能。它会对写入进行分组，使用指数退避重试失败的请求，并调用成功和错误回调，以便你跟踪进度。

### 分析并将结果写回

将一个时间窗口的数据查询到 Polars 或 pandas 中，运行滚动平均值或[异常检测](https://thenewstack.io/how-to-tame-alert-fatigue-with-time-series-databases/)，并将标记过的数据点写入新表（如 `anomalies`）。同样的模式也可以处理降采样，即通过定时脚本将原始数据汇总为每小时的平均值，并将它们写入另一个具有更长保留策略的数据库中。

### 将数据从边缘端发送到云端

在你的设备旁边运行 [InfluxDB 3 Core](https://www.influxdata.com/products/influxdb/)。在本地保留较短的保留期，并使用 Core 处理引擎官方的[简单数据复制器插件](https://docs.influxdata.com/influxdb3/enterprise/plugins/library/official/simple-data-replicator/)将数据转发到 Cloud。当网络中断时，该插件会将数据排队在磁盘上，并在网络恢复时发送积压的数据。

### 连接现有的 InfluxDB 应用程序

InfluxDB 3 Cloud 接受 v1 `/write` 和 v2 `/api/v2/write` 端点的写入，并支持 InfluxQL 以及 SQL 查询。通过更改 URL 和 Token，许多现有的 Telegraf 配置、脚本和客户端应用程序都可以迁移过来。

### 锁定访问权限

为每个应用程序创建一个独立的 Token，限定其所需的数据库权限，并设置过期时间。运行 `influxdb3 show tokens` 来审计现有的 Token，并删除不再使用的 Token。

## 开始使用 InfluxDB 3 Cloud

在很短的时间内，你就创建了一个 InfluxDB 3 Cloud 实例，通过 CLI 登录，设置了一个带有保留期和限定权限 Token 的数据库，并用 Python 写入和查询了[时序数据](https://thenewstack.io/zero-shot-forecast-chronos-influxdb/)。这涵盖了大多数应用程序所需的循环，即收集数据、存储数据以及随时间对数据提出疑问。你从这里构建的仪表板、边缘部署以及其他一切都建立在它的基础之上。

> “由于 InfluxData 托管了数据库，你的时间可以投入到数据本身，而不是容量规划、存储和升级。”

由于 InfluxData 托管了数据库，你的时间可以投入到数据本身，而不是容量规划、存储和升级。[开始你的 InfluxDB 3 Cloud 试用](https://www.influxdata.com/influxdb3-cloud-signup/)并在几分钟内开始写入数据。当你准备深入了解时，[InfluxDB 3 Cloud 文档](https://docs.influxdata.com/influxdb3/cloud/)详细介绍了写入、查询和管理。
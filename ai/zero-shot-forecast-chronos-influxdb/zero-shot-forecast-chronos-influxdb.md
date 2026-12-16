
<!--
title: 什么是时间序列基础模型？
cover: https://cdn.thenewstack.io/media/2026/12/9f3656fa-alex-shuper-pn88e7yhn0w-unsplash-1024x683.jpg
summary: 本文介绍了时间序列基础模型及其零样本预测能力，并以亚马逊的 Chronos-2 和 InfluxDB 3 为例，展示了如何通过定时插件自动抓取电力需求数据并实现未来24小时的精准预测与可视化。
-->

本文介绍了时间序列基础模型及其零样本预测能力，并以亚马逊的 Chronos-2 和 InfluxDB 3 为例，展示了如何通过定时插件自动抓取电力需求数据并实现未来24小时的精准预测与可视化。

> 译自：[What are time series foundation models?](https://thenewstack.io/zero-shot-forecast-chronos-influxdb/)
> 
> 作者：Peter Barnett

![Abstract 3D green and black digital waveform surging into sharp peaks, illustrating zero-shot time series forecasting.](https://cdn.thenewstack.io/media/2026/12/9f3656fa-alex-shuper-pn88e7yhn0w-unsplash-1024x683.jpg)

**7月22日，德克萨斯州电网的每小时电力需求** [创下了 91.1 GW 的历史纪录](https://www.eia.gov/todayinenergy/detail.php?id=67906)。届时，为当晚用电高峰做准备的时间窗口已经所剩无几。真正有用的预测本应在前一天给出，那时运营商还可以采取行动。那么，仅凭三天的小时级读数，模型能多大程度地预测出需求何时达到峰值、峰值又会有多高？

传统的预测方法意味着需要为每一个时间序列去拟合和维护一个模型，当你有成百上千个序列时，这种方法就会崩溃。[时间序列基础模型](https://thenewstack.io/google-timesfm-3-multivariate-forecasting/)改变了这一点，它们可以对从未见过的时间序列数据进行预测，且无需任何训练步骤。亚马逊的开源时间序列模型 Chronos-2 能够接收序列的近期历史数据并返回概率预测，且无需在你的数据上进行训练。

> “时间序列基础模型改变了这一点，它们可以对从未见过的时间序列数据进行预测，且无需任何训练步骤。”

在本教程中，你将每小时从美国能源信息署（US Energy Information Administration）拉取真实的 ERCOT 电力需求数据，并将其存储在[时间序列数据库](https://www.influxdata.com/learn/what-is-time-series-data-and-analysis/)中。然后，你将使用 Chronos-2 预测未来 24 小时的数据，将真实数据与预测结果进行图表对比，并查看模型在创纪录当天的表现。所有这些都在 InfluxDB 3 内部运行。

你将学习如何：

* 使用 Docker Compose 运行 [InfluxDB 3](https://thenewstack.io/how-a-python-processing-engine-speeds-time-series-data-processing/) 和 InfluxDB 3 Explorer
* 编写一个定时处理引擎（Processing Engine）插件，直接从 API 摄取数据
* 使用官方 Chronos-2 插件添加零样本预测

## 什么是时间序列基础模型？

时间序列基础模型是在海量的真实和合成[时间序列数据](https://thenewstack.io/influxdata-ceo-evan-kaplan-interview/)集上预训练而成的，就像大语言模型在文本上进行预训练一样。它们以零样本（zero-shot）方式工作：向模型提供序列的历史记录，它就会返回预测结果。

这里没有针对每个序列的训练、调优或重新训练流水线。一个模型可以服务于多个序列，并根据简短的历史记录提供有用的预测。输出是概率性的，因此你可以获得可以转化为预测区间的量化指标（quantiles）。所有这些意味着机器学习运维工作大大减少。然而，它们并非魔法；在生产环境中使用之前，请务必在您自己的数据上对照简单的基准线来检查预测结果。

> “这里没有针对每个序列的训练、调优或重新训练流水线。一个模型可以服务于多个序列，并根据简短的历史记录提供有用的预测。”

[Chronos-2](https://www.amazon.science/blog/introducing-chronos-2-from-univariate-to-universal-forecasting) 是亚马逊的时间序列基础模型，由亚马逊科学团队发布。它是一个拥有 1.2 亿参数、仅编码器（encoder-only）的模型，支持单变量、多变量和协变量预测。它返回分位数预测，因此你可以获得中位数加上一系列可能的结果，并最多接受 8,192 个上下文 Token。它采用 Apache 2.0 许可证，在 CPU 上运行，因此较轻的工作负载不需要 GPU。InfluxData 为 [InfluxDB 3 处理引擎](https://docs.influxdata.com/influxdb3/enterprise/plugins/)推出了官方的 Chronos 预测插件，这也是本教程中我们要使用的工具。

## 入门指南

两个处理引擎触发器（triggers）就能完成所有工作。一个每小时获取最新的 ERCOT 需求；另一个每 6 小时预测未来 24 小时。[InfluxDB Explorer](https://docs.influxdata.com/influxdb3/explorer/) 对这两张表进行图表展示。无需额外的服务、调度程序或模型服务器。

![Infographic of the tutorial pipeline.](https://cdn.thenewstack.io/media/2026/12/7629f900-image-1024x563.png)

### 前提条件

### 创建项目文件夹

插件文件夹将存放你的插件代码：

```

mkdir chronos-influxdb &amp;&amp; cd chronos-influxdb
mkdir plugins

```

### 创建 .env 文件

该文件将保存两个秘密：你的 EIA 密钥和一个随机密钥，用于在容器重启时保持 Explorer 保存的连接。Docker Compose 会自动读取 `.env` 并填充 `compose.yaml` 中的每个 $`{...}`。这可以防止 EIA 密钥出现在任何拥有 Token 即可读取的触发器设置中。为了防止 EIA 密钥进入你的 Shell 历史记录，请改用编辑器添加该行。如果以后更改了 `.env`，请再次运行 docker `compose up -d` 以使其生效。

```

echo "EIA_API_KEY=paste-your-eia-key-here" &gt; .env
echo "SESSION_SECRET_KEY=$(openssl rand -hex 32)" &gt;&gt; .env

```

### 创建你的 Docker Compose 文件

该文件配置 Docker 运行启用了处理引擎的 InfluxDB 3 Core，以及 InfluxDB 3 Explorer。

```

services:
  influxdb3-core:
    image: influxdb:3.12.2-core
    container_name: influxdb3-core
    ports:
      - "127.0.0.1:8181:8181"
    command:
      - influxdb3
      - serve
      - --node-id=node0
      - --object-store=file
      - --data-dir=/var/lib/influxdb3/data
      - --plugin-dir=/plugins
      - --virtual-env-location=/var/lib/influxdb3/venv
      # Optional: allow more than 432 Parquet files per query
      # (for longer history; see the query file limit note).
      # - --query-file-limit=1000
    environment:
      EIA_API_KEY: ${EIA_API_KEY}
      HF_HOME: /var/lib/influxdb3/hf_cache
    volumes:
      - influxdb3-data:/var/lib/influxdb3
      - ./plugins:/plugins:ro

  explorer:
    image: influxdata/influxdb3-ui:1.11.2
    container_name: influxdb3-explorer
    ports:
      - "127.0.0.1:8888:8080"
    environment:
      SESSION_SECRET_KEY: ${SESSION_SECRET_KEY}
    volumes:
      - explorer-db:/db

volumes:
  influxdb3-data:
  explorer-db:

```

有几个细节值得了解：

* 两个端口都绑定到 `127.0.0.1`，因此只有你的机器可以访问它们，甚至在你创建 Token 之前也是如此。
* `influxdb3-data` 卷保存了你的数据、[Python 软件包](https://thenewstack.io/the-top-5-python-packages-and-what-they-do "Python packages")以及下载的模型，因此这三者在执行 `docker compose down` 和 `up` 后依然存在。
* 你的 `plugins` 文件夹是以只读方式挂载的：InfluxDB 可以运行你的插件代码，但永远不能更改它。

现在，使用以下命令启动所有内容：

### 创建管理员 Token

从输出中复制它（它以 `apiv3_` 开头且只显示一次），然后导出它。

```

docker exec influxdb3-core influxdb3 create token --admin

```

```

export INFLUXDB3_AUTH_TOKEN="paste-your-token-here"

```

你的 Shell 会在下面的命令中填充 `$INFLUXDB3_AUTH_TOKEN`。在任何新的终端中都要重新导出它。

### 创建数据库

```

docker exec influxdb3-core influxdb3 create database energy \
  --token "$INFLUXDB3_AUTH_TOKEN"

```

### 安装 Chronos 插件所需的 Python 软件包

此 requirements 文件的第一行将 pip 指向 PyTorch 的纯 CPU 构建版本

```

cat &gt; plugins/requirements.txt &lt;&lt;'EOF'
--extra-index-url https://download.pytorch.org/whl/cpu
torch
chronos-forecasting
influxdata-plugin-utils
EOF

```

```

docker exec influxdb3-core influxdb3 install package \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  -r /plugins/requirements.txt

```

安装应该需要几分钟时间。

### 连接 Explorer

打开 http://localhost:8888 并选择 **Add Server**，然后输入名称、URL `http://influxdb3-core:8181`（Compose 服务名称）以及你的 Token。

![Screenshot of the "Add New Server" function in Explorer.](https://cdn.thenewstack.io/media/2026/12/6bbe6a5c-image-1024x649.png)

*在 Explorer 中添加 InfluxDB 3 Core 连接。URL 使用了 Compose 服务名称。*

### 关于 InfluxDB 3 Core 查询文件限制的说明

默认情况下，InfluxDB 3 Core 限制每个查询最多包含 432 个 Parquet 文件（[`--query-file-limit`](https://docs.influxdata.com/influxdb3/core/reference/config-options/#query-file-limit)）。Core 以 10 分钟为单位存储数据，因此最多可覆盖 72 小时。如果在不同时间写入相同的 10 分钟块，则覆盖的时间会更短。本教程保持在默认限制内：它预测 72 小时的历史记录，每小时的电力需求只写入一次，并且每六小时刷新一次预测。务必按时间过滤查询。对于更长的历史记录，取消注释 `compose.yaml` 中的 `--query-file-limit`，代价是需要更多内存和更慢的查询。或者使用 [InfluxDB 3 Enterprise](https://www.influxdata.com/products/influxdb3-enterprise/)，它会压缩文件以在更大的数据集上保持查询性能。

## 每小时摄取 ERCOT 需求数据

[EIA-930](https://www.eia.gov/electricity/930-content/about.html) 是来自美国本土 48 州平衡管理局的每小时数据。每个 UTC 时间戳标志着其小时的结束。[API](https://www.eia.gov/opendata/documentation.php) 每个请求最多返回 5,000 行，数值为字符串。

每次运行都会向 InfluxDB 查询它拥有的最新小时数据，并且只获取更新的小时数据。首次运行会加载最近的 72 小时数据。此后，每小时的数据只写入一次。

创建 `plugins/eia_ingest.py`：

```

import json
import os
import urllib.error
import urllib.parse
import urllib.request
from datetime import datetime, timedelta, timezone

EIA_URL = "https://api.eia.gov/v2/electricity/rto/region-data/data/"


def newest_stored_hour(influxdb3_local, region):
    """Return the newest hour already in grid_demand, or None if there is none."""
    try:
        rows = influxdb3_local.query(
            "SELECT max(time) AS last FROM grid_demand "
            "WHERE region = $region AND time &gt; now() - INTERVAL '3 days'",
            {"region": region},
        )
    except Exception:
        return None  # grid_demand doesn't exist until the first write
    if not rows or rows[0]["last"] is None:
        return None
    return datetime.fromtimestamp(rows[0]["last"] / 1e9, tz=timezone.utc)


def fetch_eia(api_key, params):
    url = EIA_URL + "?" + urllib.parse.urlencode(params)
    request = urllib.request.Request(url, headers={"X-Api-Key": api_key})
    with urllib.request.urlopen(request, timeout=30) as resp:
        return json.load(resp)["response"]["data"]


def process_scheduled_call(influxdb3_local, call_time, args=None):
    args = args or {}
    region = args.get("region", "ERCO")
    backfill_hours = int(args.get("backfill_hours", "72"))
    api_key = os.environ.get("EIA_API_KEY")
    if not api_key:
        influxdb3_local.error("EIA_API_KEY is not set in the InfluxDB container")
        return

    params = {
        "frequency": "hourly",
        "data[0]": "value",
        "facets[respondent][]": region,
        "facets[type][]": "D",
        "sort[0][column]": "period",
    }
    last = newest_stored_hour(influxdb3_local, region)
    if last is None:
        # First run: the newest backfill_hours hours that EIA has published.
        params.update({"sort[0][direction]": "desc", "length": backfill_hours})
    else:
        # Later runs: only hours newer than the newest one stored.
        start = last + timedelta(hours=1)
        params.update({
            "sort[0][direction]": "asc",
            "start": start.strftime("%Y-%m-%dT%H"),
            "length": 5000,
        })

    try:
        rows = fetch_eia(api_key, params)
    except urllib.error.HTTPError as err:
        influxdb3_local.error(f"EIA request failed with HTTP {err.code}; check EIA_API_KEY in .env")
        return
    except urllib.error.URLError as err:
        influxdb3_local.error(f"Cannot reach the EIA API: {err.reason}")
        return

    written = 0
    for row in rows:
        if row["value"] is None:
            continue  # EIA sometimes publishes an hour before its value
        ts = datetime.strptime(row["period"], "%Y-%m-%dT%H").replace(tzinfo=timezone.utc)
        line = LineBuilder("grid_demand")
        line.tag("region", row["respondent"])
        line.float64_field("demand_mwh", float(row["value"]))
        line.time_ns(int(ts.timestamp()) * 1_000_000_000)
        influxdb3_local.write(line)
        written += 1

    influxdb3_local.info(f"Wrote {written} new hours of {region} demand")

```

处理引擎提供了 `LineBuilder` 和 `influxdb3_local`。现在创建每小时触发器。 `--path` 是相对于插件目录的路径，`--trigger-arguments` 设置了区域和回填长度。

```

docker exec influxdb3-core influxdb3 create trigger \
  --database energy \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  --path "eia_ingest.py" \
  --trigger-spec "every:1h" \
  --trigger-arguments "region=ERCO,backfill_hours=72" \
  eia_ingest

```

`every:1h` 触发器会在下一个整点开始运行，而不是在你创建它的时候。为了现在加载数据，创建一个每分钟运行一次的临时副本：

```

docker exec influxdb3-core influxdb3 create trigger \
  --database energy \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  --path "eia_ingest.py" \
  --trigger-spec "every:1m" \
  --trigger-arguments "region=ERCO,backfill_hours=72" \
  eia_ingest_now

```

等待一分钟让插件运行，然后检查日志中是否有 `Wrote 72 new hours of ERCO demand`。如果你看到 `EIA request failed with HTTP 403`，请修复 .env 中的密钥并运行 `docker compose up -d` 以确认你的 API Token 有效且能够从 API 请求数据。

```

docker exec influxdb3-core influxdb3 query --database _internal \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  "SELECT event_time, trigger_name, log_text FROM system.processing_engine_logs WHERE event_time &gt; now() - INTERVAL '1 hour' ORDER BY event_time DESC LIMIT 10"

```

然后删除临时触发器，以便每小时触发器接管。

```

docker exec influxdb3-core influxdb3 delete trigger \
  --database energy \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  --force \
  eia_ingest_now

```

要检查数据，请打开 **Query Data > Data Explorer**，选择 energy 数据库，运行此查询并将视图切换为 **Line**。EIA 发布数据有短暂延迟，因此最新的数据点可能会有一到两个小时的滞后。Explorer 以浏览器的时区显示时间，而数据则是以 UTC 存储的。

```

SELECT time, demand_mwh
FROM grid_demand
WHERE time &gt; now() - INTERVAL '72 hours'
ORDER BY time

```

![Chart showing three days of ERCOT demand.](https://cdn.thenewstack.io/media/2026/12/25dc148f-image-1024x640.png)

*由摄取插件加载的三天 ERCOT 需求数据。*

## 预测未来 24 小时

[Chronos 插件](https://docs.influxdata.com/influxdb3/core/plugins/library/official/chronos-forecasting/)读取历史窗口，运行 Chronos-2，并将预测结果作为常规表写回。`gh:` 前缀直接从[插件库](https://docs.influxdata.com/influxdb3/core/plugins/)加载它，因此无需下载任何内容。

```

docker exec influxdb3-core influxdb3 create trigger \
  --database energy \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  --path "gh:influxdata/chronos_forecasting/chronos_forecasting.py" \
  --trigger-spec "cron:0 5 */6 * * *" \
  --trigger-arguments "source_measurement=grid_demand,field=demand_mwh,window=72h,horizon_steps=24,model=amazon/chronos-2,target_measurement=demand_forecast" \
  chronos_forecast

```

这些参数的作用：

* `source_measurement` 和 `field:` 要预测的序列。
* `window=72h:` 72 小时的历史记录，保持在 Core 默认查询文件限制内。
* `horizon_steps=24`: 按照数据的小时步长进行 24 步预测，即 24 小时。
* `model=amazon/chronos-2`: 插件默认使用较小的 `chronos-bolt-tiny`，因此需要显式设置 Chronos-2。
* `target_measurement=demand_forecast`: 要查询的简单表名。
* `cron:0 5 */6 * * *`: 每 6 小时运行一次，在 UTC 时间 00:05、06:05、12:05 和 18:05。5 分钟的偏移量允许每小时的摄取先完成，因此每个预测都从最新的一小时开始。每次运行都会重写接下来的 24 小时，因此运行次数越少，每小时的文件就越少。

`demand_forecast` 中的每一行代表未来的一小时，从最后一个实际数据点之后的下一步开始：

* 字段：`forecast`（中位数）、`lower_80/upper_80` 和 `lower_50/upper_50`（80% 和 50% 区间的边界），以及 `step`、`points_read` 和 `run_time`。
* 标签：`field`、`model`、`source_measurement` 以及序列标签 `region`。

要立即获得第一次预测，请使用相同的一分钟技巧：

```

docker exec influxdb3-core influxdb3 create trigger \
  --database energy \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  --path "gh:influxdata/chronos_forecasting/chronos_forecasting.py" \
  --trigger-spec "every:1m" \
  --trigger-arguments "source_measurement=grid_demand,field=demand_mwh,window=72h,horizon_steps=24,model=amazon/chronos-2,target_measurement=demand_forecast" \
  chronos_forecast_now

```

首次运行还会下载模型权重（约 450 MB）。重新运行数据摄取部分的日志查询，直到看到 `Wrote 24 forecast rows`，然后删除临时触发器。

```

docker exec influxdb3-core influxdb3 delete trigger \
  --database energy \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  --force \
  chronos_forecast_now

```

后续运行会复用已加载的模型，或者在重启后从 influxdb3-data 卷中的缓存重新加载，在 CPU 上预测本身只需不到一秒钟。如果它在摄取获取数据之前运行，日志会显示 `Table 'grid_demand' not found`，或者在点数少于 10 个时显示 `too_few_points`。

## Explorer 中的实际数据与预测对比

以下查询返回过去 48 小时的实际需求、预测及其 80% 的置信区间。将其粘贴到 Data Explorer 中并选择 **Line**。

```

SELECT time,
       demand_mwh AS actual,
       CAST(NULL AS DOUBLE) AS forecast,
       CAST(NULL AS DOUBLE) AS lower_80,
       CAST(NULL AS DOUBLE) AS upper_80
FROM grid_demand
WHERE time &gt; now() - INTERVAL '48 hours'
UNION ALL
SELECT time, CAST(NULL AS DOUBLE), forecast, lower_80, upper_80
FROM demand_forecast
WHERE time &gt; now() - INTERVAL '24 hours'
ORDER BY time

```

![Chart showing actual demand, then the Chronos-2 forecast and its 80% prediction interval.](https://cdn.thenewstack.io/media/2026/12/ea8b2b30-image-1024x640.png)

*实际需求，随后是 Chronos-2 预测及其 80% 预测区间。*

图表会自动保持更新。新的需求数据在每小时初到达，新的预测则在 UTC 时间 00:05、06:05、12:05 和 18:05 到达。

每次运行都会覆盖它所涵盖的小时数，因此该表保留了每个小时的最新预测。过去小时的预测会保留，因此你很快就能看到预测与实际数据的并排对比。

## 扩展教程

以下是将你在此构建的内容进行扩展的一些方法：

* **利用更多历史数据。** 数周的上下文使 Chronos-2 能够了解工作日和周末的模式。提高 Core 上的 `--query-file-limit`，或者迁移到 InfluxDB 3 Enterprise，它会压缩文件以保持长范围查询的快速。
* **衡量准确性。** 使用预测来源标签保留每次运行的预测。将其与实时数据、EIA 自己的日内预测（同一路由中的类型 DF）以及季节性朴素基准进行比较。
* **规划峰值。** Chronos-2 返回从 1% 到 99% 的分位数，插件默认写入 50% 和 80% 的区间。添加 95% 和 99% 的上限可以提供关于需求可能达到多高的容量规划视图。
* **标记异常。** 当新数据落在预测范围之外很远时标记异常并发出警报。
* **添加你对未来的了解。** 将节假日、维护窗口或温度预报作为协变量传递给 Chronos-2，以在已知事件周围使预测更加精确。
* **预测更多区域。** 为每个平衡管理局（如 PJM 或 NYIS）添加一个摄取触发器，并带有其自己的 `region` 参数。然后将 `group_by=region` 添加到预测触发器中，以便每个区域获得自己的预测。
* **按需预测。** 相同的插件支持 HTTP 触发器，该触发器以 JSON 形式为应用程序和笔记本返回预测。

## 总结

现在真实的电网数据每小时流入，Chronos-2 每六小时预测未来 24 小时，Explorer 将两者完美展示。无需模型训练，也无需运行额外的服务。

> “同样的两个触发器适用于 InfluxDB 中的任何序列，从服务器到传感器。”

同样的两个触发器适用于 InfluxDB 中的任何序列，从服务器到传感器。

[下载 InfluxDB 3](https://www.influxdata.com/influxdb-signup/) 并将 Chronos 插件指向你自己的数据。浏览[插件库](https://docs.influxdata.com/influxdb3/core/plugins/library/official/)了解更多处理引擎插件，看看如何结合它们从数据中挖掘更多价值。

文章来源：[Build a zero-shot time series forecast with Chronos-2 and InfluxDB 3](https://thenewstack.io/zero-shot-forecast-chronos-influxdb/)，原载于 [The New Stack](https://thenewstack.io)。
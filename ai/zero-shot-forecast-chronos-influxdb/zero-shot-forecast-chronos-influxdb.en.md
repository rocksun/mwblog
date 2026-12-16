![Abstract 3D green and black digital waveform surging into sharp peaks, illustrating zero-shot time series forecasting.](https://cdn.thenewstack.io/media/2026/12/9f3656fa-alex-shuper-pn88e7yhn0w-unsplash-1024x683.jpg)

**On July 22, hourly electricity demand on the Texas grid** [hit a record 91.1 GW](https://www.eia.gov/todayinenergy/detail.php?id=67906). By then, the window to prepare for that evening’s peak had already narrowed. The useful forecast would have come a day earlier, when operators could still act on it. So how close can a model get to predicting when demand will peak, and how high it will go using just three days of hourly readings?

Classic forecasting can mean fitting and maintaining a model for every series, which breaks down when you have hundreds or thousands. [Time series foundation models](https://thenewstack.io/google-timesfm-3-multivariate-forecasting/) change this by forecasting on [time series data](https://www.influxdata.com/learn/what-is-time-series-data-and-analysis/) they have never seen before, with no training step required. Chronos-2, Amazon’s open-source time series model, provides a series’ recent history and returns a probabilistic forecast, with no training on your data.

> “Time series foundation models change this by forecasting on time series data they have never seen before, with no training step required.”

In this tutorial, you’ll pull real ERCOT electricity demand from the US Energy Information Administration every hour and store it in a [time series database](https://www.influxdata.com/learn/what-is-time-series-database/). Then you’ll forecast the next 24 hours with Chronos-2, chart real data against the forecast, and see how the model did on the record day. Everything runs inside InfluxDB 3.

You’ll learn how to:

* Run [InfluxDB 3](https://thenewstack.io/how-a-python-processing-engine-speeds-time-series-data-processing/) and InfluxDB 3 Explorer with Docker Compose
* Write a scheduled Processing Engine plugin that ingests data directly from an API
* Add zero-shot forecasting with the official Chronos-2 plugin

## What are time series foundation models?

Time series foundation models are pretrained on massive collections of real and synthetic [time series data](https://thenewstack.io/influxdata-ceo-evan-kaplan-interview/), the way LLMs are pretrained on text. They work zero-shot: hand the model a series’ history, and it returns a forecast.

There is no per-series training, tuning, or retraining pipeline. One model serves many series and gives useful forecasts from short histories. The output is probabilistic, so you get quantiles you can turn into prediction intervals. All of this means far less ML operations work. However, they are not magic; check forecasts against simple baselines on your own data before relying on them in production.

> “There is no per-series training, tuning, or retraining pipeline. One model serves many series and gives useful forecasts from short histories.”

[Chronos-2](https://www.amazon.science/blog/introducing-chronos-2-from-univariate-to-universal-forecasting) is Amazon’s time series foundation model, released by the Amazon Sciences team. It is a 120M-parameter encoder-only model that handles univariate, multivariate, and covariate forecasting. It returns quantile forecasts, so you get a median plus a range of likely outcomes, and accepts up to 8,192 context tokens. It is Apache 2.0 licensed and runs on CPU, so you don’t need a GPU for lighter workloads. InfluxData ships an official Chronos forecasting plugin for the [InfluxDB 3 Processing Engine](https://docs.influxdata.com/influxdb3/enterprise/plugins/), which is what we’ll use in this tutorial.

## Getting started

Two Processing Engine triggers do all the work. One fetches the latest ERCOT demand every hour; the other forecasts the next 24 hours every 6 hours. [InfluxDB Explorer](https://docs.influxdata.com/influxdb3/explorer/) charts both tables. No extra services, schedulers, or model servers.

![Infographic of the tutorial pipeline.](https://cdn.thenewstack.io/media/2026/12/7629f900-image-1024x563.png)

### Prerequisites

### Create the project folder

The plugins folder will hold your plugin code:

```

mkdir chronos-influxdb &amp;&amp; cd chronos-influxdb
mkdir plugins

```

### Create a .env file

This file will hold two secrets: your EIA key and a random key that keeps Explorer’s saved connection across container restarts. Docker Compose reads `.env` automatically and fills in each $`{...}` in `compose.yaml`. This keeps the EIA key out of trigger settings, which anyone with a token can read. To keep the EIA key out of your shell history, add that line in an editor instead. If you change `.env` later, run docker `compose up -d` again to apply it.

```

echo "EIA_API_KEY=paste-your-eia-key-here" &gt; .env
echo "SESSION_SECRET_KEY=$(openssl rand -hex 32)" &gt;&gt; .env

```

### Create your Docker compose file

This file configures Docker to run InfluxDB 3 Core with the Processing Engine enabled, plus InfluxDB 3 Explorer.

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

A few details are worth knowing:

* Both ports bind to `127.0.0.1`, so only your machine can reach them, even before you create a token.
* The `influxdb3-data` volume holds your data, the [Python packages](https://thenewstack.io/the-top-5-python-packages-and-what-they-do "Python packages"), and the downloaded model, so all three survive `docker compose down` and `up`.
* Your `plugins` folder is mounted read-only: InfluxDB can run your plugin code but never change it.

Now, start everything with the following command:

### Create an admin token

Copy it from the output (it starts with `apiv3_` and is shown only once), then export it.

```

docker exec influxdb3-core influxdb3 create token --admin

```

```

export INFLUXDB3_AUTH_TOKEN="paste-your-token-here"

```

Your shell fills in `$INFLUXDB3_AUTH_TOKEN` in the commands below. Export it again in any new terminal.

### Create a database

```

docker exec influxdb3-core influxdb3 create database energy \
  --token "$INFLUXDB3_AUTH_TOKEN"

```

### Install the Python packages the Chronos plugin needs

The first line of this requirements file points pip at PyTorch’s CPU-only builds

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

The installation should take a few minutes.

### Connect Explorer

Open http://localhost:8888 and select **Add Server**, then enter a name, the URL `http://influxdb3-core:8181` (the Compose service name), and your token.

![Screenshot of the "Add New Server" function in Explorer.](https://cdn.thenewstack.io/media/2026/12/6bbe6a5c-image-1024x649.png)

*Adding the InfluxDB 3 Core connection in Explorer. The URL uses the Compose service name.*

### A note on InfluxDB 3 Core’s query file limit

InfluxDB 3 Core limits each query to 432 Parquet files by default ([`--query-file-limit`](https://docs.influxdata.com/influxdb3/core/reference/config-options/#query-file-limit)). Core stores data in 10-minute files, so that covers up to 72 hours. It covers less if the same 10-minute block is written at different times. This tutorial stays inside the default: it forecasts 72 hours of history, writes each hour of demand only once, and refreshes the forecast every six hours. Always filter queries by time. For longer histories, uncomment `--query-file-limit` in `compose.yaml`, at the cost of more memory and slower queries. Or use [InfluxDB 3 Enterprise](https://www.influxdata.com/products/influxdb3-enterprise/), which compacts files to maintain query performance across larger datasets.

## Ingesting ERCOT demand every hour

[EIA-930](https://www.eia.gov/electricity/930-content/about.html) is hourly data from balancing authorities across the Lower 48 states. Each UTC timestamp marks the end of its hour. The [API](https://www.eia.gov/opendata/documentation.php) returns at most 5,000 rows per request, with values as strings.

Each run asks InfluxDB for the newest hour it has and fetches only newer hours. The first run loads the 72 most recent hours. After that, it writes each hour once.

Create `plugins/eia_ingest.py`:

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

The Processing Engine supplies `LineBuilder` and `influxdb3_local`. Now create the hourly trigger. `--path` is relative to the plugin directory, and `--trigger-arguments` sets the region and backfill length.

```

docker exec influxdb3-core influxdb3 create trigger \
  --database energy \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  --path "eia_ingest.py" \
  --trigger-spec "every:1h" \
  --trigger-arguments "region=ERCO,backfill_hours=72" \
  eia_ingest

```

An `every:1h` trigger first runs at the top of the next hour, not when you create it. To load data now, create a temporary copy that runs every minute:

```

docker exec influxdb3-core influxdb3 create trigger \
  --database energy \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  --path "eia_ingest.py" \
  --trigger-spec "every:1m" \
  --trigger-arguments "region=ERCO,backfill_hours=72" \
  eia_ingest_now

```

Wait a minute for the plugin to run, then check the logs for `Wrote 72 new hours of ERCO demand`. If you see an `EIA request failed with HTTP 403` instead, fix the key in .env and run `docker compose up -d` to confirm your API token is valid and able to request data from the API.

```

docker exec influxdb3-core influxdb3 query --database _internal \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  "SELECT event_time, trigger_name, log_text FROM system.processing_engine_logs WHERE event_time &gt; now() - INTERVAL '1 hour' ORDER BY event_time DESC LIMIT 10"

```

Then delete the temporary trigger so the hourly one takes over.

```

docker exec influxdb3-core influxdb3 delete trigger \
  --database energy \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  --force \
  eia_ingest_now

```

To check the data, open **Query Data > Data Explorer**, select the energy database, run this query, and switch the view to **Line**. EIA publishes with a short delay so that the newest point may be an hour or two old. Explorer shows times in your browser’s time zone, while the data is stored in UTC.

```

SELECT time, demand_mwh
FROM grid_demand
WHERE time &gt; now() - INTERVAL '72 hours'
ORDER BY time

```

![Chart showing three days of ERCOT demand.](https://cdn.thenewstack.io/media/2026/12/25dc148f-image-1024x640.png)

*Three days of ERCOT demand, loaded by the ingest plugin.*

## Forecasting the next 24 hours

The [Chronos plugin](https://docs.influxdata.com/influxdb3/core/plugins/library/official/chronos-forecasting/) reads a window of history, runs Chronos-2, and writes the forecast back as a regular table. The `gh:` prefix loads it straight from the [plugin library](https://docs.influxdata.com/influxdb3/core/plugins/), so there is nothing to download.

```

docker exec influxdb3-core influxdb3 create trigger \
  --database energy \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  --path "gh:influxdata/chronos_forecasting/chronos_forecasting.py" \
  --trigger-spec "cron:0 5 */6 * * *" \
  --trigger-arguments "source_measurement=grid_demand,field=demand_mwh,window=72h,horizon_steps=24,model=amazon/chronos-2,target_measurement=demand_forecast" \
  chronos_forecast

```

What the arguments do:

* `source_measurement` and `field:` the series to forecast.
* `window=72h:` 72 hours of history, which stays inside Core’s default query file limit.
* `horizon_steps=24`: 24 steps at the data’s hourly spacing, so 24 hours.
* `model=amazon/chronos-2`: the plugin defaults to the smaller `chronos-bolt-tiny`, so set Chronos-2 explicitly.
* `target_measurement=demand_forecast`: a simple table name to query.
* `cron:0 5 */6 * * *`: every 6 hours, at 00:05, 06:05, 12:05 and 18:05 UTC. The 5-minute offset lets the hourly ingest finish first, so each forecast starts from the newest hour. Each run rewrites the next 24 hours, so fewer runs mean fewer files per hour.

Each row in `demand_forecast` is one future hour, starting one step after the last actual:

* Fields: `forecast` (the median), `lower_80/upper_80` and `lower_50/upper_50` (the bounds of the 80% and 50% intervals), plus `step`, `points_read` and `run_time`.
* Tags: `field`, `model`, `source_measurement`, and the series tag `region`.

For a first forecast now, use the same one-minute trick:

```

docker exec influxdb3-core influxdb3 create trigger \
  --database energy \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  --path "gh:influxdata/chronos_forecasting/chronos_forecasting.py" \
  --trigger-spec "every:1m" \
  --trigger-arguments "source_measurement=grid_demand,field=demand_mwh,window=72h,horizon_steps=24,model=amazon/chronos-2,target_measurement=demand_forecast" \
  chronos_forecast_now

```

The first run also downloads the model weights (about 450 MB). Rerun the log query from earlier during the data ingestion section until you see `Wrote 24 forecast rows`, then delete the temporary trigger.

```

docker exec influxdb3-core influxdb3 delete trigger \
  --database energy \
  --token "$INFLUXDB3_AUTH_TOKEN" \
  --force \
  chronos_forecast_now

```

Later runs reuse the loaded model or reload it from the cache in the influxdb3-data volume after a restart, and the forecast itself takes under a second on CPU. If it runs before ingest has data, the log shows `Table 'grid_demand' not found`, or `too_few_points` with fewer than 10 points.

## Actual data vs forecast in Explorer

The query below returns the last 48 hours of actual demand, the forecast, and its 80% band. Paste it into Data Explorer and pick **Line**.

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

*Actual demand, then the Chronos-2 forecast and its 80% prediction interval.*

The chart keeps itself current. New demand arrives at the top of every hour, and a new forecast arrives at 00:05, 06:05, 12:05, and 18:05 UTC.

Each run overwrites the hours it covers, so the table holds the latest forecast for every hour. Forecasts for past hours stay, so you can soon see forecasts and actual data side by side.

## Extending the tutorial

Here are a few ways you can take what you’ve built here and expand on it:

* **Utilize more historical data.** Weeks of context let Chronos-2 learn weekday and weekend patterns. Raise `--query-file-limit` on Core, or move to InfluxDB 3 Enterprise, which compacts files so long ranges stay fast.
* **Measure accuracy.** Keep each run’s forecast with a forecast-origin tag. Compare it against live data, EIA’s own day-ahead forecast (type DF in the same route), and a seasonal-naive baseline.
* **Plan for peaks.** Chronos-2 returns quantiles from 1% to 99%, and the plugin writes 50% and 80% intervals by default. Adding 95% and 99% upper bounds gives a capacity-planning view of how high demand could go.
* **Flag anomalies.** Flag anomalies when new data falls far outside the forecast range, and alert on it.
* **Add what you know about the future.** Pass holidays, maintenance windows, or a temperature forecast to Chronos-2 as covariates to sharpen forecasts around known events.
* **Forecast more regions.** Add an ingest trigger per balancing authority, such as PJM or NYIS, with its own `region` argument. Then add `group_by=region` to the forecast trigger so each region gets its own forecast.
* **Forecast on demand.** The same plugin supports an HTTP trigger that returns a forecast as JSON for apps and notebooks.

## Wrapping up

Real grid data now flows in every hour, Chronos-2 forecasts the next 24 hours every six hours, and Explorer shows both. No model training and no extra service to run.

> “The same two triggers work for any series in InfluxDB, from servers to sensors.”

The same two triggers work for any series in InfluxDB, from servers to sensors.

[Download InfluxDB 3](https://www.influxdata.com/influxdb-signup/) and point the Chronos plugin at your own data. Browse the [plugin library](https://docs.influxdata.com/influxdb3/core/plugins/library/official/) for more Processing Engine plugins to see how you can combine them to do more with your data.

The post [Build a zero-shot time series forecast with Chronos-2 and InfluxDB 3](https://thenewstack.io/zero-shot-forecast-chronos-influxdb/) appeared first on [The New Stack](https://thenewstack.io).
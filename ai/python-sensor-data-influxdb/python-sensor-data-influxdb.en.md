![Glowing blue abstract data streams on a dark background, illustrating managed time series data](https://cdn.thenewstack.io/media/2026/12/ea418e1f-getty-images-kknwenggw6k-unsplash-1024x576.jpg)

**Reading a sensor from Python takes a few lines of code**, but figuring out where to keep the readings is the harder part. A CSV file works until you want the average for each room over the last hour, or until a second device starts writing to it. A database solves that, but now you have a server to run, storage to plan, and upgrades to schedule.

> “Reading a sensor from Python takes a few lines of code, but figuring out where to keep the readings is the harder part.”

A [managed time series database](https://thenewstack.io/influxdb-3-cloud-azure/) takes that work off your hands. In this tutorial, you’ll write an hour of simulated sensor readings from Python and query them with SQL. The examples use [InfluxDB 3 Cloud](https://www.influxdata.com/products/influxdb3-cloud/), which has a free trial. You will:

1. Sign up for an InfluxDB 3 Cloud trial and find your instance.
2. Install the `influxdb3` CLI and log in.
3. Create a database and a token for your application.
4. Write and query sensor data with the InfluxDB 3 Python client library.

## Before you start

You need three things for this tutorial:

* An email address for your InfluxData account. You’ll use the account to sign in to the Admin UI and the CLI.
* A terminal on macOS or Linux for the CLI steps. Most setup steps also have an Admin UI path.
* Python 3.10 or later for the client library. Python 3.11 or later gives the best performance.

## Create your InfluxDB 3 Cloud trial

Go to the [InfluxDB 3 Cloud signup page](https://www.influxdata.com/influxdb3-cloud-signup/) and fill in the form. InfluxData sends a confirmation email. Click the link in it to confirm your account. The trial runs for up to 30 days from your first login or until you use its 2,500 credits, whichever comes first.

### Sign in and find your instance URL

The Admin UI, at [console.influxdata.com](http://console.influxdata.com), is where you manage your instance. To connect the CLI and your applications to your InfluxDB 3 Cloud Instance, you need its instance URL. Here’s how to find it:

1. Go to [console.influxdata.com](https://console.influxdata.com/) and sign in with your InfluxData account.
2. Select your instance, then select **Overview** in the navigation.
3. In the **Instance Details** card, copy the **Instance URL**. It looks like `https://<instance-id>.enterprise.influxdb.io.`

If your instance doesn’t appear yet, it’s still provisioning. Check the signup email for next steps.

![InfluxDB Cloud overview page displaying trial instance status, region, and deployment details.](https://cdn.thenewstack.io/media/2026/12/b539e0ec-image1-1024x489.png)

### Install the influxdb3 CLI

The CLI ships inside the InfluxDB 3 Enterprise download. You use it only as a client, since InfluxData runs the server. On macOS or Linux, run:

```

curl -O https://www.influxdata.com/d/install_influxdb3.sh \
  && sh install_influxdb3.sh enterprise --version 3.12.3

```

When the installer asks for an installation type, choose Simple Download. Skip the prompts that offer to start a server.

### Connect and log in

Point the CLI at the instance URL  you copied earlier:

```

export INFLUXDB3_HOST_URL=https://<instance-id>.enterprise.influxdb.io

```

Then log in with your InfluxData account:

```

influxdb3 auth login --oauth

```

The CLI prints a URL and a one-time code. Open the URL, enter the code, and approve the request. The CLI saves your session for later commands.

Check that it worked:

You should see a table of databases that includes `_internal`. If login fails with a JSON parsing error, you’ve probably set the console address instead of the instance URL.

### Create a database

A database holds tables of [time series data](https://www.influxdata.com/learn/what-is-time-series-data-and-analysis/). Each database has a retention period that controls how long data is kept before being deleted; if no retention policy is set, the data is stored indefinitely. For the trial account, data will be stored for 15 days after the trial ends.

Create a database that keeps data for 30 days:

```

influxdb3 create database --retention-period 30d get-started

```

In the Admin UI, the same thing is under **Databases.**

![InfluxDB Create Database modal setting a 30-day automatic data retention period.](https://cdn.thenewstack.io/media/2026/12/447f5aa3-image4-1024x559.png)

### Create a database token

Your login is for you. Applications should use a database token, which can read or write only the databases you choose and can’t change the instance. The Admin UI calls these *“Resource Tokens.”*

```

influxdb3 create token \
  --permission "db:get-started:read,write" \
  --name "get-started-python"

```

The command prints a token that starts with `apiv3_`. **It’s shown only once.** If you lose it, delete it and create a new one.

In the Admin UI, go to **Tokens** and click the “Create New” button and select “Resource Token” Pick your database and select **Read** and **Write**.

![InfluxDB Create Resource Token dialog configuring read-write permissions and expiration date.](https://cdn.thenewstack.io/media/2026/12/9ead569c-image3-1024x526.png)

## Write and query data with Python

With a database and your token ready, you can connect from code. The [InfluxDB 3 Python client library](https://github.com/InfluxCommunity/influxdb3-python) handles both directions with writes over HTTP or gRPC and queries over Apache Arrow Flight, which returns results as Arrow tables that convert straight to pandas or Polars dataframes.

### Set up the Python project

Create a virtual environment and install the client library and pandas:

```

python3 -m venv .venv
source .venv/bin/activate
pip install influxdb3-python pandas

```

Store the connection details in environment variables, so the token stays out of your code:

```

export INFLUX_HOST=https://<instance-id>.enterprise.influxdb.io
export INFLUX_DATABASE=get-started
read -s INFLUX_TOKEN && export INFLUX_TOKEN   # paste the token from Create a database token, then press Enter

```

> “These names are deliberately different from the CLI’s. If you set INFLUXDB3\_AUTH\_TOKEN, the CLI uses that token instead of your login, and admin commands start failing with 403 errors.”

These names are deliberately different from the CLI’s. If you set `INFLUXDB3_AUTH_TOKEN`, the CLI uses that token instead of your login, and admin commands start failing with 403 errors.

### Write data

This script simulates an hour of readings from three rooms, one per room per minute. Each reading is a `Point`: a table name (`home`), a tag that identifies the source (`room`), fields that hold the values (`temp` and `hum`), and a timestamp.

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

# One reading per room per minute for the last hour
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

Run it:

The client converts each `Point` to line protocol, the text format InfluxDB ingests, and sends all 180 in one request. You don’t create the `home` table first. InfluxDB creates it, with its tag and field columns, on the first write.

### Query data

InfluxDB 3 speaks SQL. `query_dataframe()` runs a query and returns a pandas DataFrame. Pass `frame_type="polars"` if you prefer Polars.

```

# query_data.py
import os

from influxdb_client_3 import InfluxDBClient3

client = InfluxDBClient3(
    host=os.environ["INFLUX_HOST"],
    token=os.environ["INFLUX_TOKEN"],
    database=os.environ["INFLUX_DATABASE"],
)

# Average temperature and humidity per room over the last hour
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

# 15-minute averages for one room, ready to chart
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

The first query summarizes each room. The second uses `date_bin()` to group readings into 15-minute windows, the standard way to downsample a time series in SQL. Windows line up with the clock (:00, :15, :30, :45), so a one-hour range usually spans five windows, with a partial one at each end. Both filter on `time`, which InfluxDB uses to skip data it doesn’t need to read. Keep a time filter in your queries as your data grows.

If a query comes back empty right after a write, wait a few seconds and run it again. New writes can take a moment to become queryable.

You can also see the data in the Admin UI’s query view, or run the same SQL from the CLI with `influxdb3 query --database get-started "SELECT * FROM home LIMIT 5"`.

![InfluxDB SQL query editor showing five rows of temperature and humidity results.](https://cdn.thenewstack.io/media/2026/12/e93a04d9-image2-1024x521.png)

## What to try next

You now have a working instance and a pattern for getting data in and out. Here are six projects that build on it.

### Collect real metrics with Telegraf

[Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) is InfluxData’s [open source collection agent](https://thenewstack.io/the-power-of-tig-stack-mastering-time-series-data-management/), with input plugins for system metrics, MQTT, Kafka, databases, and hundreds of other sources. Point its InfluxDB output at your instance URL with your database token, and you have live data flowing in minutes.

### Load historical data from files

The Python client’s `write_file()` imports CSV, JSON, Parquet, Feather, and ORC files, and `write_dataframe()` creates a pandas or Polars DataFrame directly. For large imports, turn on batching with `WriteOptions`. It groups writes, retries failures with exponential backoff, and calls your success and error callbacks so you can track progress.

### Analyze and write the results back

Query a window of data into Polars or pandas, run a rolling average or [an anomaly check](https://thenewstack.io/how-to-tame-alert-fatigue-with-time-series-databases/), and write the flagged points to a new table such as `anomalies`. The same pattern handles downsampling, a scheduled script that rolls raw data up into hourly averages and writes them to another database with a longer retention policy.

### Send data from the edge to the cloud

Run [InfluxDB 3 Core](https://www.influxdata.com/products/influxdb/) next to your devices. Keep a short retention period locally and forward data to Cloud with the official [Simple data replicator plugin](https://docs.influxdata.com/influxdb3/enterprise/plugins/library/official/simple-data-replicator/) from Core’s Processing Engine. The plugin queues data on disk while the network is down and sends the backlog when it returns.

### Connect existing InfluxDB applications

InfluxDB 3 Cloud accepts writes on the v1 `/write` and v2 `/api/v2/write` endpoints, and queries in InfluxQL as well as SQL. Many existing Telegraf configs, scripts, and client apps can move over by changing the URL and token.

### Lock down access

Create a separate token for each application, scoped to the databases it needs, with an expiry date. Run `influxdb3 show tokens` to audit what exists, and delete tokens you no longer use.

## Get started with InfluxDB 3 Cloud

In a short amount of time, you created an InfluxDB 3 Cloud instance, logged in from the CLI, set up a database with a retention period and a scoped token, and wrote and queried [time series data](https://thenewstack.io/zero-shot-forecast-chronos-influxdb/) from Python. That covers the loop most applications need, which is collecting data, storing it, and asking questions of it over time. Dashboards, edge deployments, and everything else you build from here sit on top of it.

> “Because InfluxData manages the database, your time goes into your data instead of capacity planning, storage, and upgrades.”

Because InfluxData manages the database, your time goes into your data instead of capacity planning, storage, and upgrades. [Start your InfluxDB 3 Cloud trial](https://www.influxdata.com/influxdb3-cloud-signup/) and start writing data in minutes. When you’re ready to go further, the [InfluxDB 3 Cloud documentation](https://docs.influxdata.com/influxdb3/cloud/) covers writing, querying, and administration in depth.

The post [Store and query sensor data in Python without running a database](https://thenewstack.io/python-sensor-data-influxdb/) appeared first on [The New Stack](https://thenewstack.io).
# HOWTO - Quickly setup OTEL and Datadog for metrics, logs and APM traces

***
This guide will walk you through all the steps to quickly setup an OTEL collector on an Ubuntu VM - or in a Docker container - and configure it to export metrics, logs and APM traces to Datadog via the OTEL Datadog exporter. For this guide we assume that you already have a Datadog instance up and running and can access the API Key. We will also assume that you have an Ubuntu VM up and running. We will describe:
 - How you install a distribution of the OTEL contrib on Ubuntu,
 - The OTEL configuration file,
 - How you can quickly test the configuration with cURL to send log and trace JSON payloads to the OTEL collector.

At this point you can chose 2 routes:
  * 1.a below to install the **OTEL collector on an Ubuntu VM**,
  * 1.b below to install the **OTEL collector as a Docker container**.

Choose wisely :)

***
## 1.a Install the OTEL collector distribution on an Ubuntu VM
SSH to the Ubuntu VM from your laptop terminal.

Download the [latest release of the OTEL contrib](https://github.com/open-telemetry/opentelemetry-collector-releases/releases) for your architecture. The following command downloads the OTEL contrib v0.96.0 for a VM running on Mac M1:

`# wget https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v0.96.0/otelcol-contrib_0.96.0_linux_arm64.rpm`

Install the OTEL collector package:

`# sudo rpm -ivh otelcol-contrib_0.96.0_linux_arm64.rpm `

Verify the package is properly installed by checking the version:

`# otelcol-contrib --version`

`otelcol-contrib version 0.96.0`

Verify the OTEL collector process is up and running:

`# ps -ef | grep otel`

`otelcol+   57010       1  0 12:19 ?        00:00:16 /usr/bin/otelcol-contrib --config=/etc/otelcol-contrib/config.yaml`

Once running the OTEL collector endpoint you will use is [http://localhost:4318/v1/logs](http://localhost:4318/v1/logs) for logs and [http://localhost:4318/v1/traces](http://localhost:4318/v1/traces) for traces.

_**Go to step 2. to configure the OTEL collector.**_

## 1.b Install the OTEL collector distribution as a Docker container
With this method, we pull the OTEL collector image and run the OTEL collector as a Docker container. When we run the OTEL collector we pass it the configuration file. Please refer to step 2. for details on the configuration. **You will not run step 2.** since the OTEL collector configuration file is passed to the Docker container when we run it. You will simply download the configuration file locally on your laptop and pass it to container.

Pull the latest OTEL collector image:

`# docker pull otel/opentelemetry-collector-contrib`

Download the OTEL collector configuration file:

`# wget wget -O ./config.yaml https://github.com/obiyann/otel/raw/main/config.yaml`

Run the Docker container:

`# docker run -d -p 4317:4317 -p 4318:4318 --name otelcol -v "$(pwd)"/config.yaml:/etc/otelcol-contrib/config.yaml otel/opentelemetry-collector-contrib`

This will run the OTEL collector and map the ports 4317 (GRPC) and 4318 (HTTP) to the localhost. We pass the configuration file you just downloaded to the container.

Once the container is running the OTEL collector endpoint you will use is [http://localhost:4318/v1/logs](http://localhost:4318/v1/logs) for logs and [http://localhost:4318/v1/traces](http://localhost:4318/v1/traces) for traces.

_**Go to step 3. to send logs and traces to the OTEL collector with Datadog as the backend.**_

## 2. Configure the OTEL collector for metrics, logs and APM traces (#### for the Ubuntu VM option only ####)
The default OTEL contrib configuration is `/etc/otelcol-contrib/config.yaml`.

Replace the content of the current configuration in `/etc/otelcol-contrib/config.yaml` with [this configuration](https://github.com/obiyann/otel/blob/main/config.yaml). **Replace `<YOUR_DD_API_KEY>` with your Datadog instance API key**.

Save the configuration file and restart the OTEL collector:

`# sudo service otelcol-contrib restart`

You can verify the configuration is correct and the OTEL collector is running properly by checking the OTEL collector logs (in journalctl):

`# journalctl -f`

Verify the OTEL collector process is up and running:

`# ps -ef | grep otel`

`otelcol+   57010       1  0 12:19 ?        00:00:16 /usr/bin/otelcol-contrib --config=/etc/otelcol-contrib/config.yaml`

**Description of the OTEL collector configuration file:**

An OTEL collector configuration file is made of 4 parts:
* A list of **`receivers`**: what are the difference sources from which you collect metrics, logs and traces? An otlp endpoint (basically and HTTP or GRPC API endpoint), a log file, a list of host metrics.
* A list of **`processors`**: do you need to process the data you receive? For example change the date format in a log payload or set a number of additional attributes like `time` and `observed_time` for the logs.
* A list of **`exporters`**: what are the possible destinations for your metrics, logs and traces? Datadog? Splunk? Others?
* A list of **`services`**: where do you want to push the data metrics, logs and APM traces collected by the OTEL collector? Datadog, Splunk, others? The data destination can be different for metrics, logs and APM traces, and you can configure multiple for metrics, logs and APM traces. This is the glue. This is where you link receiver/processor/exporter


In the configuration framework we use for this guide, here is what we have:
* **`receivers`**:
  * `otlp`: a HTTP and GRPC endpoint (default port for HTTP is 4318, default port for GRPC is 4317),
  * `hostmetrics`: a series of host metrics that we want to collect (paging, cpu and disk) on the host on which the OTEL collector is installed,
  * `filelog`: a log file (`var/log/syslog`).
* **`processors`**:
  * a batch buffer to buffer metrics, logs and APM traces that will be sent to Datadog,
  * a log transformer in which we set the `time` and `time_observed` attributes for logs,
* **`exporters`**:
  * a `datadog` exporter Datadog instance defined by its API `key`. You can also set the Datadog site by adding a `site` entry in the dictionary,
  * a `debug` exporter to activate the OTEL debug logs for troubleshooting.
* **`services`**:
  * **`metrics`**: the metrics receiver is `hostmetrics`. The processor is `batch`. Metrics are pushed to the exporter `datadog`. 
  * **`traces`**: the traces receiver is `otlp` (the OTEL collector endpoint). The processor is `batch` and `transform/example`. Traces are pushed to the exporter `datadog` (and `debug` to get the OTEL collector debug logs - visible in `journalctl`).
  * **`logs`**: the logs receiver is `otlp` (the OTEL collector endpoint). The processor is `batch` and `transform/example`. Logs are pushed to the exporter `datadog` (and `debug` to get the OTEL collector debug logs - visible in `journalctl`).

_**Go to step 3. to send logs and traces to the OTEL collector with Datadog as the backend.**_

## 3. Pushing metrics, logs and traces to Datadog
Now that the OTEL collector is configured to push metrics, logs and traces to Datadog, we can test the architecture.

### Metrics:
Metrics are automatically collected every 10s. You can view the metrics in Datadog by navigating to _Infrastructure > Infrastructure List_ and selecting the hostname on which the OTEL collector was installed (you can also filter the host list with `host:<HOSTANME>`.

![](https://github.com/obiyann/otel/blob/main/hostmetrics.png)

### Logs
Use the [cURL command example](https://github.com/obiyann/otel/blob/main/logs_curl_payload) to push a log JSON payload to Datadog. It is important to set the `time` and `time_observed` attributes to a recent timestamp so the log doesn't get dropped by the Datadog log ingest API (logs are dropped if older than 18 days). Use [https://www.epochconverter.com/]https://www.epochconverter.com/ to get the Unix Epoch time. Verify the cURL command doesn't return any error. You should receive a `HTTP/1.1 200 OK` response + `{"partialSuccess":{}}`.
You can view the log in Datadog by navigating to _Logs > Search_. Make sure you select a view in the past 15 min or 1 hour. In the query bar type "**Datadog was here**" (body text of the log we sent) and you should be able to see the log we just sent with cURL.

![](https://github.com/obiyann/otel/blob/main/logs.png)

### Traces
Use the [cURL command example](https://github.com/obiyann/otel/blob/main/traces_curl_payload) to push a trace JSON payload to Datadog. Verify the cURL command doesn't return any error. You should receive a `HTTP/1.1 200 OK` response + `{"partialSuccess":{}}`.
You can view the trace in Datadog by navigating to _APM > Traces_. Make sure you select a view in the past 15 min or 1 hour. In the query bar type "**Datadog was here**" (body text of the log we sent) and you should be able to see the log we just sent with cURL.

![](https://github.com/obiyann/otel/blob/main/traces.png)

**Voilà!**






## Feedback:
Comments, bugs, questions: [yannick.guillerm@datadoghq.com](mailto:yannick.guillerm@datadoghq.com)
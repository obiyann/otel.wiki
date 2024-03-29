# HOWTO - Quickly setup OTEL and Datadog for metrics, logs and APM traces

***
This guide will guide you through all the steps to quickly setup an OTEL collector on an Ubuntu VM and configure it to export metrics, logs and APM traces to Datadog via the OTEL Datadog exporters. For this guide we assume that you already have a Datadog instance up and running and can access the API Key. We will also assume that you have an Ubuntu VM up and running. We will describe:
 - How you install a distribution of the OTEL contrib on Ubuntu,
 - The OTEL configuration file,
 - How you can quickly test the configuration with cURL to send log and trace payloads to the OTEL collector.

***
1. Install the OTEL contrib distribution on the Ubuntu VM
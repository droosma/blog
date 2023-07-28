---
title: My first OpenTelemetry exporter in Go
description: Understanding how the OpenTelemetry collector works by creating my first exporter
slug: first-opentelemetry-exporter
date: 2023-07-26 00:00:00+0000
original: true
categories:
    - Development
tags:
    - Go
    - OpenTelemetry
---

Ever sins I discovered the joy that is [OpenTelemetry](https://opentelemetry.io/) for application monitoring and the abstraction it allows for using [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
I have advocated for this way to working at several of my customers, and with great success.

Having used the Collector for a while now, I have been more and more curious as to how it works under the hood. So I decided to start digging into the code and see if I could understand how it works.
Having been playing around with OpenAI and Large Language Models the last couple of weeks, I came up with the Idea of creating a service that would act like a SRE Agent Assistant. It would analyze the logs, metrics and traces of the application and when detecting issues, it would create a GitHub issue.

I used this idea as an opportunity to accomplish two objectives at once, it's actually three as I have never touched [Go](https://go.dev/) before, and learn more about the what the OpenTelemetry Collector actually does under the hood when sending it's received metrics to the configured destinations.

## Building a custom collector

To be able to run, test and debug your custom exporter, you will need to build a custom collector. The OpenTelemetry documentation has a [great guide](https://opentelemetry.io/docs/collector/custom-collector/) on how to do this. But as this is my first stab at Go and growing more and more grumpy about the changes I have to subject my development machine to every time I want to try something new. I decided to take the [devcontainer](https://containers.dev/) route.

the basic `devcontainer.json` is pretty straight forward.

```JSON
{
  "name": "Go",
  "image": "mcr.microsoft.com/devcontainers/go:0-1-bullseye",
  "forwardPorts": [4317,4318],
  "postCreateCommand": "bash .devcontainer/postCreateCommand.sh"
}
```

As you can see I use the `postCreateCommand` to call an external script. This is because to be able to build the custom collector there are some dependencies that need to be satisfied. I could have done this in the `devcontainer.json` file itself, but I prefer to keep it as clean as possible. The downside of this approach is that when my editor, Visual Studio Code, detects a change to `devcontainer.json` it will offer to rebuild and relaunch the container. When you chose to put all your dependencies in a separate file like this you will have to manually rebuild the container.
I could not get the commands included in the `postCreateCommand.sh` to run successfully inside of `devcontainer.json`, so in an attempt to limit the amount of jack shaving I would have to do to get this working, I decided to go with this approach.

We also open up the default OpenTelemetry ports 4317 and 4318, so we can send data to the custom collector from our application.

```bash
go install go.opentelemetry.io/collector/cmd/builder@latest
```

This will install the `builder` command, which we will use to build the custom collector.
Next we will need a manifest file, this file will tell the builder what to build.

```yaml
dist:
  name: otelcol-custom
  description: Local OpenTelemetry Collector binary
  output_path: /tmp/dist
  otelcol_version: 0.80.0
  debug_compilation: true
exporters:
  - gomod: go.opentelemetry.io/collector/exporter/loggingexporter v0.80.0
receivers:
  - gomod: go.opentelemetry.io/collector/receiver/otlpreceiver v0.80.0
processors:
  - gomod: go.opentelemetry.io/collector/processor/batchprocessor v0.80.0
```

As I'm using a `devcontainer` to work on this project, there is an issue with the configuration of `output_path`, if you want to change it check out the section on `output_path` below. [^1]

I chose to store the file as `otelcol-builder.yaml` and placed it in the root of my repository, you can now build the custom collector by running the following command.


```bash
builder --config=otelcol-builder.yaml
```

This will create a `otelcol-custom` binary in the `/tmp/dist` folder. You can now run this binary to start the custom collector.
But before we can run the custom collector we will need to create a configuration file for it. I chose to store this file as `config.yaml` in the root of my repository.
I started out with just the `logging` exporter, as this is the easiest way to see if the custom collector is working.

```yaml
receivers:
  otlp:
    protocols:
      http:
      grpc:
processors:
  batch:
exporters:
  logging:
    verbosity: detailed
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: 
        - logging
    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: 
        - logging
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: 
        - logging
```

With this file in place, all that is left is to run the following command and take it for a spin, you should see the logs, metrics and traces being logged to the console.

```bash
/tmp/dist/otelcol-custom --config=config.yaml
```

## Scaffolding the exporter

## Debugging the exporter

[^1]: changing the `output_path`

    As I was annoyed that the `output_path` pointed to a location inside of the container, I tried to change it to a location on my local machine by changing it to `/workspaces/opentelemetry-embedding-exporter/otelcol-custom` but this did not work. Executing the build command resulted in the following error.

    ```bash
    Error: failed to compile the OpenTelemetry Collector distribution: exit status 1. Output:
    error obtaining VCS status: exit status 128
        Use -buildvcs=false to disable VCS stamping.
    ```

    I'm sure it should be possible, but to again avoid a massive jack that needs shaving, I accepted it and moved on. If you know how to do this, please let me know.
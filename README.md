# JfrExporter

Send JFR events to time series databases and OpenTelemetry collectors.

Now in "beta", feedback welcome!

Makes use of [JFR Event Streaming](https://openjdk.org/jeps/349) as found in hotspot based JDK 14+.

The InfluxDB time series database can be used as storage for the metrics,
and an OTLP collector (HTTP or gRPC) can ingest the same JFR data as OpenTelemetry metrics, with optional sampled stack traces as logs.

The metrics are displayed in a Grafana dashboard, as shown in the following screenshots.

CPU, Heap, Threads and Memory Allocation Rate:
![dashboard overview 1](images/dashboard-6.jpg)

Garbage Collection events:
![dashboard overview 2](images/dashboard-8.jpg)

Large allocation samples and Big Allocations:
![dashboard overview 3](images/dashboard-7.jpg)

Java Monitor waits and enters:
![dashboard overview 4](images/dashboard-4.jpg)

Network reads and writes:
![dashboard overview 5](images/dashboard-5.jpg)

Native memory usage:
![dashboard overview nmt](images/dashboard-native-memory.jpg)

Container CPU throttle:
![dashboard cpu throttle](images/dashboard-container-cpu-throttle.jpg)

For some events stacktraces are present, such as where in the code a big memory allocation took place.
(see screenshot below)

## Steps

To use JfrExporter:

1. create a database in InfluxDB (or use an existing one)
2. download and put the agent jar on the classpath, point it to InfluxDB
3. create a datasource in Grafana for the InfluxDB database
4. import the Grafana dashboard from the `dashboards` directory, choose InfluxDB datasource
5. start the application
6. optional: start load test

## Download

Direct [download version 0.5.0](https://github.com/perfana/jfr-exporter/releases/download/0.5.0/jfr-exporter-0.5.0.jar)

Download the latest release from the [releases page](https://github.com/perfana/jfr-exporter/releases).

## Agent

To use JfrExporter simply add `-javaagent:/path/to/jfr-exporter.jar` to your JVM arguments.

There is no need to enable JFR in the JVM arguments (`-XX:StartFlightRecording`).

Options can be sent as `-javaagent:/path/to/jfr-exporter.jar=option1=value1,option2=value2`.

For OTLP over HTTP, use the collector base URL and let jfr-exporter append the signal path internally.
Example: `-javaagent:/path/to/jfr-exporter.jar=duration=PT30s,otlpEndpoint=http://localhost:4318,otlpSignal=metrics,otlpFormat=json`

To additionally expose discovered executor pools over JMX, add `enableExecutorMBeans`.
Example: `-javaagent:/path/to/jfr-exporter.jar=duration=PT30s,enableExecutorMBeans`
When `enableExecutorMBeans` is used without `otlpEndpoint` or `influxUrl`, jfr-exporter runs in true MBeans-only mode: it does not start JFR event streaming or metric export, and only keeps the executor JMX MBeans active.

Example: `-javaagent:/path/to/jfr-exporter.jar=debug,tag=service/afterburner`, which will enable
debug logging and set the tag `service` to `afterburner`.

When used as agent, there is no need to add JFR activation to the JVM arguments.

Be aware that some shells require a backslash before the equal signs.

## Standalone

JfrExporter can also be used as a standalone application, for example to monitor a running process.

The monitored process needs to be started with JFR enabled: `-XX:StartFlightRecording`

```bash
Usage: java JfrExporter 
 --debug,-d 
 --disableStackTraces
 --processId,-p <processId> 
 --duration <ISO-duration> 
 --tag <tag-name>/<tag-value>,
 --bigObjectThreshold <bytes>
  --bigObjectSampleWeightThreshold <bytes>
  --otlpEndpoint <otlpEndpoint>
  --otlpProtocol <http|grpc>
  --otlpSignal <metrics>
  --otlpFormat <protobuf|json>
  --enableExecutorMBeans
  --stacktraceLogSample <N>
  --influxUrl <influxUrl> 
  --influxDatabase <influxDatabase>
  --influxUser <influxUser> 
  --influxPassword <influxPassword>

```

Multiple tags can be specified.

The default InfluxDB database name is `jfr`.

Use `--disableStackTraces` to limit stack traces to only the first three frames.

### Examples

Connect to process with id 1234 and send events with service name afterburner-fe to InfluxDB:
```bash
java -jar jfr-exporter.jar --processId 1234 \
  --tag service/afterburner-fe --tag systemUnderTest/afterburner --tag testEnvironment/performance-test \
  --duration PT30s --influxUrl http://localhost:8086
```

Export the same metrics to an OpenTelemetry HTTP collector:
```bash
java -jar jfr-exporter.jar --processId 1234 \
  --tag service/afterburner-fe --tag systemUnderTest/afterburner --tag testEnvironment/performance-test \
  --duration PT30s --otlpEndpoint http://localhost:4318 --otlpSignal metrics --otlpFormat json
```

Export the same metrics to an OpenTelemetry gRPC collector:
```bash
java -jar jfr-exporter.jar --processId 1234 \
  --tag service/afterburner-fe --tag systemUnderTest/afterburner --tag testEnvironment/performance-test \
  --duration PT30s --otlpProtocol grpc --otlpEndpoint http://localhost:4317 --otlpSignal metrics
```

Also send sampled stack traces as OTLP logs, for 1 in every 100 events:
```bash
java -jar jfr-exporter.jar --processId 1234 \
  --tag service/afterburner-fe \
  --duration PT30s --otlpEndpoint http://localhost:4318 --stacktraceLogSample 100
```

To enable extra monitoring, such as safe points, or different thresholds, 
use a saved JFR profile in the JDK used, for example saved as `mySettings`: `-XX:StartFlightRecording:settings=mySettings`

## OpenTelemetry (OTLP)

Set `--otlpEndpoint` to export to an OTLP collector instead of InfluxDB.
If both `--otlpEndpoint` and `--influxUrl` are set, OTLP is used.

### Endpoint and protocol

* HTTP: `--otlpEndpoint http://localhost:4318`
* gRPC: `--otlpProtocol grpc --otlpEndpoint http://localhost:4317`

Give the collector base URL only.
Do not include a signal path such as `/v1/metrics`: jfr-exporter adds it for HTTP.

### Metrics

Numeric JFR event values are sent as OpenTelemetry metrics.
Stack traces are not part of the metrics.

`--otlpSignal` currently only supports `metrics`.

OTLP/HTTP posts to `/v1/metrics`. Choose the payload with `--otlpFormat`:
* `protobuf` (default): `Content-Type: application/x-protobuf`
* `json`: `Content-Type: application/json`

There is also an allocation size recorder: `jfr.object.allocation.bytes`.

### Stack traces as logs

Use `--stacktraceLogSample N` to send the stack trace of 1 in every N events as an OTLP log record.
For example `--stacktraceLogSample 100` for large allocations.
The default is `0`: no logs.

Details:
* The sample counter is kept per event type, so frequent events do not hide rare ones.
* The stack trace is in the attribute `code.stacktrace`.
* The record has the same tags and fields as the metric. Correlate by tags and timestamp.
* JFR events carry no trace context, so no trace id or span id is attached.
* Logs follow `--otlpProtocol`: HTTP posts to `/v1/logs`.
* Logs are always protobuf, also when `--otlpFormat json` is set.

## Events

These JFR events are processed: 
* CPU load
* Thread count
* Classes loaded
* Garbage Collection (GC) events
* Safe points
* Memory (heap usage, large allocations)
* Network read/write
* Java Monitor waits and enters
* Native Memory usage
* Container CPU and Memory (CPU Throttling, Memory request exceeded count)
* Thread context switch rate
* ForkJoin common pool activity
* Custom thread executor activity
* Virtual Threads (JDK 21+)

ForkJoin common-pool monitoring is exported through a lightweight sampler inside jfr-exporter rather than a built-in JFR event. It emits `forkjoin-pool` with `activeThreadCount` as the primary value and `poolSize` plus `queuedTaskCount` as numeric extra fields.
Custom application executors discovered by the Java agent are sampled the same way and emitted as `executor-pool` with `activeThreadCount` as the primary value plus `poolSize` and `queueSize` as numeric extra fields. The agent discovers these pools by instrumenting common executor factory methods and thread-pool constructors in the injected application.

If `enableExecutorMBeans` is set in javaagent mode, those discovered executors are also exposed as JMX MBeans under `io.perfana.jfr:type=ExecutorPool,name=<pool>`. Each MBean exposes `ActiveThreadCount`, `PoolSize`, `CorePoolSize`, `MaximumPoolSize`, `LargestPoolSize`, `QueueSize`, `RemainingQueueCapacity`, `TaskCount`, `CompletedTaskCount`, `QueueType`, `IsScheduledExecutor`, `PoolName`, `Origin`, `ExecutorClass`, and `Terminated`.
For `ScheduledThreadPoolExecutor`, `QueueSize` may include delayed or periodic tasks waiting for their trigger time, not only immediately runnable backlog. `IsScheduledExecutor` and `QueueType` help distinguish that case.
Tomcat executors backed by `org.apache.tomcat.util.threads.ThreadPoolExecutor` are also discovered by the Java agent and exposed through the same `io.perfana.jfr:type=ExecutorPool,...` MBeans, even when Tomcat's own `Catalina:*` MBeans are not enabled.
The common ForkJoin pool is also exposed as `io.perfana.jfr:type=ForkJoinPool,name=common` with attributes such as `Parallelism`, `PoolSize`, `ActiveThreadCount`, `RunningThreadCount`, `QueuedTaskCount`, `QueuedSubmissionCount`, `StealCount`, and `Quiescent`.
Using `enableExecutorMBeans` on its own is the lightest option when you only want JMX visibility for discovered executors.

For reference: [list of JFR events](https://sap.github.io/SapMachine/jfrevents/).

## Virtual Threads

Virtual thread metrics are collected automatically on **JDK 21 or later**. On older JVMs the events are silently skipped.

| Measurement | Field | Description |
|---|---|---|
| `virtual-threads` | `activeCount` | Number of currently active virtual threads. Emitted on each start and end event. |
| `virtual-thread-pinned` | `duration-ns` | Duration (ns) a virtual thread was pinned to its carrier thread. Only events ≥ 20 ms are reported. Includes a stack trace to identify the pinning code. |
| `virtual-thread-submit-failed` | `count` | A virtual thread could not be submitted to the scheduler (e.g. queue full). Extra fields: `javaThreadId`, `exceptionMessage`. |

### Pinned virtual threads

A virtual thread is *pinned* when it cannot be unmounted from its carrier thread — typically because it holds a `synchronized` lock or is executing native code. Pinning reduces the effectiveness of the virtual thread scheduler and can cause latency spikes. The `virtual-thread-pinned` measurement with its stack trace helps identify which code is causing the pinning.

> **JDK 24+:** [JEP 491](https://openjdk.org/jeps/491) eliminated pinning caused by `synchronized` blocks, so this event fires far less often on JDK 24 or later. Pinning inside native frames remains possible on all versions.

## Stack traces

Stack traces for several events are sent to InfluxDB.
For OpenTelemetry, see [Stack traces as logs](#stack-traces-as-logs).
Via the dashboard you can see the details by clicking in the stacktrace columns.

Example of a big memory allocation stacktrace:
![stacktrace example 1](images/stacktrace-2.jpg)

## Native Memory

To see the native memory usage, enable Native Memory Tracking (NMT) on the process command line by adding:

    -XX:NativeMemoryTracking=summary
    
## Dashboard

A Grafana dashboard can be imported to view the JFR metrics.

Import the dashboard in the `dashboards` directory into Grafana and
connect to an InfluxDB datasource that points to the `jfr` database.

For the dashboards to work, use the following tags:

    tag=service/<service>,tag=systemUnderTest/<systemUnderTest>,tag=testEnvironment/<testEnvironment>

For example:

    tag=service/afterburner-fe,tag=systemUnderTest/afterburner,tag=testEnvironment/performance-test

These tags are used to select the proper data for the test runs in the dashboard.

For version 0.5.0 and above use dashboard `jfr-dashboard-export-share-0.5.json`.

## Troubleshoot

Use `-Dio.perfana.jfr.debug=true` to enable debug logging or `--debug` as argument.

For tracing (more debug logging) use: `-Dio.perfana.jfr.trace=true`

Debug and tracing will output a lot of data, so only use for troubleshooting.

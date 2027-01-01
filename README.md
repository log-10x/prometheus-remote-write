# Prometheus Remote Write Protocol

[![Maven Central](https://img.shields.io/maven-central/v/com.log10x/prometheus-remote-write.svg?label=Maven%20Central)](https://central.sonatype.com/artifact/com.log10x/prometheus-remote-write)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Java Version](https://img.shields.io/badge/Java-11%2B-blue)](https://openjdk.org/)

A Java library that reads and writes [Prometheus Remote Write](https://prometheus.io/docs/concepts/remote_write_spec/) messages. It contains the generated Protocol Buffer classes.

## Features

- Protocol Buffer definitions for Prometheus Remote Write v1
- One dependency: `protobuf-java`
- Java 11 or newer
- Generated from the official Prometheus protocol specification

## Installation

### Maven

```xml
<dependency>
    <groupId>com.log10x</groupId>
    <artifactId>prometheus-remote-write</artifactId>
    <version>0.1.0-alpha</version>
</dependency>
```

### Gradle

```gradle
implementation 'com.log10x:prometheus-remote-write:0.1.0-alpha'
```

## Usage

The library provides the following protobuf message types:

- `WriteRequest` - The main request message containing time series data
- `TimeSeries` - A collection of labels and samples
- `Label` - A key-value pair for metric labels
- `Sample` - A single data point with timestamp and value

### Example: Creating a Write Request

```java
import com.log10x.prometheus.remotewrite.RemoteWrite.*;

// Create labels for the metric
Label metricName = Label.newBuilder()
    .setName("__name__")
    .setValue("my_metric")
    .build();

Label instance = Label.newBuilder()
    .setName("instance")
    .setValue("localhost:8080")
    .build();

// Create a sample with timestamp and value
Sample sample = Sample.newBuilder()
    .setValue(42.0)
    .setTimestamp(System.currentTimeMillis())
    .build();

// Create a time series
TimeSeries timeSeries = TimeSeries.newBuilder()
    .addLabels(metricName)
    .addLabels(instance)
    .addSamples(sample)
    .build();

// Create the write request
WriteRequest writeRequest = WriteRequest.newBuilder()
    .addTimeseries(timeSeries)
    .build();

// Serialize to bytes for sending over HTTP
byte[] payload = writeRequest.toByteArray();
```

Remote Write payloads are typically sent over HTTP with Snappy compression.

### Example: Parsing a Write Request

```java
import com.log10x.prometheus.remotewrite.RemoteWrite.*;

// Parse from bytes
byte[] receivedData = /* ... received from HTTP request ... */;
WriteRequest request = WriteRequest.parseFrom(receivedData);

// Process the time series
for (TimeSeries ts : request.getTimeseriesList()) {
    for (Label label : ts.getLabelsList()) {
        System.out.println(label.getName() + "=" + label.getValue());
    }
    for (Sample sample : ts.getSamplesList()) {
        System.out.println("Value: " + sample.getValue() + 
                         " at " + sample.getTimestamp());
    }
}
```

## Building from Source

### Prerequisites

- JDK 11 or higher

### Build Commands

Generate protobuf classes and build the library:

```bash
./gradlew clean build generateProto
```

### Generated Files

Generated Java classes are located at:
```
build/generated/source/proto/main/java/com/log10x/prometheus/remotewrite/
```

The built JAR files can be found at:
```
build/libs/
```

## License

MIT. See [LICENSE](LICENSE).

## Maintainer

Maintained by Log10x Inc.

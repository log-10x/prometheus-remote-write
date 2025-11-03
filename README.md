# Prometheus Remote Write Protocol

A lightweight Java library providing Protocol Buffer definitions for the [Prometheus Remote Write API specification](https://prometheus.io/docs/concepts/remote_write_spec/).

This library contains only the Java protobuf classes needed to serialize and deserialize Prometheus Remote Write protocol messages, making it ideal for applications that need to interact with Prometheus remote write endpoints.

## Features

- ✅ Protocol Buffer definitions for Prometheus Remote Write v1
- ✅ Minimal dependencies (only `protobuf-java`)
- ✅ Java 11+ compatible
- ✅ Auto-generated from official Prometheus protocol specification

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
- No IDE required (build is command-line only)

### Build Commands

Generate protobuf classes and build the library:

```bash
./gradlew clean build generateProto
```

Run tests:

```bash
./gradlew test
```

Build without tests:

```bash
./gradlew clean build -x test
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

## Local Development

### Testing with Maven Local

To install this library to your local Maven repository for testing with other projects:

```bash
./gradlew publishToMavenLocal
```

The library will be available at `~/.m2/repository` and can be used by other local projects.

### Local Publishing Credentials (Optional)

If you need to test the full publishing flow locally, add your credentials to `~/.gradle/gradle.properties`:

```properties
ossrhUsername=your-username
ossrhPassword=your-token

signingKey=-----BEGIN PGP PRIVATE KEY BLOCK-----\n...\n-----END PGP PRIVATE KEY BLOCK-----
signingPassword=your-passphrase
```

**Note:** Export your GPG key in ASCII format with newlines as `\n`:
```bash
gpg --export-secret-keys --armor YOUR_KEY_ID | awk '{printf "%s\\n", $0}'
```

## Protocol Specification

This library implements the Prometheus Remote Write protocol as documented at:
https://prometheus.io/docs/concepts/remote_write_spec/

The protocol uses Protocol Buffers for efficient serialization and is typically sent over HTTP with Snappy compression.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Maintainer

Maintained by [Dor Levi](https://github.com/dor-levi) at Log10x Inc.

## Links

- [GitHub Repository](https://github.com/log-10x/prometheus-remote-write)
- [Prometheus Documentation](https://prometheus.io/docs/)
- [Remote Write Specification](https://prometheus.io/docs/concepts/remote_write_spec/)


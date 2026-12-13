---
head:
  - - meta
    - name: description
      content: How to use UmaDB with Rust
  - - meta
    - name: keywords
      content: UmaDB, client, Rust
---
# Rust Clients for UmaDB

The Rust crate [`umadb-client`](https://crates.io/crates/umadb-client) provides both **asynchronous** and **synchronous** clients for reading and
appending events in UmaDB via the UmaDB [gRPC API](../grpc-api).

The synchronous client functions effectively as a wrapper around the asynchronous client.

The Rust clients implement the same traits and types used internally in an UmaDB server, and so
effectively represent remotely the essential internal server operations, with gRPC used as a transport
layer for inter-process communication (IPC).

The clients and common DCB structs are described below, followed by some examples.

## Connection Builder

The `UmaDbClient::new` function is the main entry point for the Rust UmaDB clients.

```rust
pub fn new(url: String) -> Self
```

It must be called with a URL. It returns an instance of `UmaDbClient`. Optional configuration options
can be set with chainable methods. Asynchronous and synchronous client instances can then be constructed with
the accumulated configuration.

If the `url` has `"https"` or `"grpcs"` then a "secure" gRPC channel using TLS will be created.
Otherwise, an "insecure" channel without TLS will be used.

### Optional Configuration

When using TLS, if the server's root certificate is not installed locally, perhaps if the server is using
a self-signed certificate, then the path to a file containing the certificate can be provided by calling
`ca_path()`.

```rust
pub fn ca_path(self, ca_path: String) -> Self
```

The `ca_path` argument should be a path to the PEM-encoded root or CA certificate used to sign the server's certificate.

The domain name used for TLS certificate verification and SNI can be overridden by calling `tls_domain()`.

```rust
pub fn tls_domain(self, domain: String) -> Self
```

The `domain` argument should exactly match a valid subject name or SAN listed inside the server's certificate.

The client can be configured to use an API key for authentication by calling `api_key()`.

```rust
pub fn api_key(self, api_key: String) -> Self
```

The `api_key` argument should be a string containing the API key to use for authentication, and must match
the server's configured API key.

The `batch_size()` method can be used to set a hint for how many events to buffer per batch when reading events.

```rust
pub fn batch_size(self, batch_size: u32) -> Self
```

The `batch_size` value can modestly affect latency and throughput. The server will also cap this value at a reasonable level.
If unset, the server will use a sensible default batch size.

### Connecting to the Server

The `connect_async()` method returns an instance of [`AsyncUmaDbClient`](#asynchronous-client).

```rust
pub async fn connect_async(&self) -> DcbResult<AsyncUmaDbClient>
```

The `connect()` method returns an instance of [`SyncUmaDbClient`](#synchronous-client).

```rust
pub fn connect(&self) -> DcbResult<SyncUmaDbClient>
```


### Connection Examples

The examples below show how to construct synchronous and asynchronous connections to UmaDB.

::: tabs
== sync
```rust
use umadb_client::UmaDbClient;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Without TLS (insecure connection)
    let client = UmaDbClient::new("http://localhost:50051".to_string())
        .connect()?;

    // With batch size hint (insecure connection)
    let client = UmaDbClient::new("http://localhost:50051".to_string())
        .batch_size(1000)
        .connect()?;

    // With TLS (system CAs)
    let client = UmaDbClient::new("https://example.com:50051".to_string())
        .connect()?;

    // With TLS (system CAs) + API key
    let client = UmaDbClient::new("https://example.com:50051".to_string())
        .api_key("umadb:example-api-key-4f7c2b1d9e5f4a038c1a".to_string())
        .connect()?;

    // With TLS (self-signed)
    let client = UmaDbClient::new("https://localhost:50051".to_string())
        .ca_path("server.pem".to_string())
        .connect()?;

    // With TLS (self-signed) + API key
    let client = UmaDbClient::new("https://example.com:50051".to_string())
        .ca_path("server.pem".to_string())
        .api_key("umadb:example-api-key-4f7c2b1d9e5f4a038c1a".to_string())
        .connect()?;

    // With TLS (self-signed) + API key + batch size hint
    let client = UmaDbClient::new("https://example.com:50051".to_string())
        .ca_path("server.pem".to_string())
        .api_key("umadb:example-api-key-4f7c2b1d9e5f4a038c1a".to_string())
        .batch_size(1000)
        .connect()?;

    Ok(())
}
```
== async
```rust
use umadb_client::UmaDbClient;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Without TLS (insecure connection)
    let client = UmaDbClient::new("http://localhost:50051".to_string())
        .connect_async().await?;

    // With batch size hint (insecure connection)
    let client = UmaDbClient::new("http://localhost:50051".to_string())
        .batch_size(1000)
        .connect_async().await?;

    // With TLS (system CAs)
    let client = UmaDbClient::new("https://example.com:50051".to_string())
        .connect_async().await?;

    // With TLS (system CAs) + API key
    let client = UmaDbClient::new("https://example.com:50051".to_string())
        .api_key("umadb:example-api-key-4f7c2b1d9e5f4a038c1a".to_string())
        .connect_async().await?;

    // With TLS (self-signed)
    let client = UmaDbClient::new("https://localhost:50051".to_string())
        .ca_path("server.pem".to_string())
        .connect_async().await?;

    // With TLS (self-signed) + API key
    let client = UmaDbClient::new("https://example.com:50051".to_string())
        .ca_path("server.pem".to_string())
        .api_key("umadb:example-api-key-4f7c2b1d9e5f4a038c1a".to_string())
        .connect_async().await?;

    // With TLS (self-signed) + API key + batch size hint
    let client = UmaDbClient::new("https://example.com:50051".to_string())
        .ca_path("server.pem".to_string())
        .api_key("umadb:example-api-key-4f7c2b1d9e5f4a038c1a".to_string())
        .batch_size(1000)
        .connect_async().await?;

    Ok(())
}
```
:::

## Asynchronous Client

The asynchronous UmaDB client implements the client-side of the gRPC API, and provides an asynchronous Rust API
for interacting with an UmaDB event store.

## Synchronous Client

The synchronous client is a thin wrapper around the asynchronous client. It provides synchronous, but otherwise
identical methods, with blocking behavior.

## Appending Events

The `append()` method writes new events to an UmaDB server.

::: tabs
== sync
```rust
fn append(
    &self,
    events: Vec<DcbEvent>,
    condition: Option<DcbAppendCondition>,
    tracking_info: Option<TrackingInfo>,
) -> DcbResult<u64>
```
== async
```rust
async fn append(
    &self,
    events: Vec<DcbEvent>,
    condition: Option<DcbAppendCondition>,
    tracking_info: Option<TrackingInfo>,
) -> DcbResult<u64>
```
:::

The `append()` method can be used to append new [`DcbEvent`](#event) instances to UmaDB atomically,
with an optional append condition and optional tracking information. Events are written in order.

Conditional appends with event UUIDs are idempotent. The server does not enforce uniqueness of events IDs.

### Parameters

| Name            | Type                                         | Description                                                                             |
|-----------------|----------------------------------------------|-----------------------------------------------------------------------------------------|
| `events`        | `Vec<`[`DcbEvent`](#event)`>`                | The list of events to append. Each includes an event type, tags, and data payload.      |
| `condition`     | `Option<`[`DcbAppendCondition`](#append-condition)`>` | Optional [append condition](#append-condition) to ensure no conflicting writes occur.   |
| `tracking_info` | `Option<`[`TrackingInfo`](#tracking-info)`>` | Optional [tracking information](#tracking-info) – for event-processing components only. |

### Return Value

Returns the sequence number (`u64`) of the last successfully appended event from this operation. This
value can be used to wait for downstream event-processing components in a CQRS system to become up-to-date.


## Reading Events

The `read()` method returns recorded events from an UmaDB server.

::: tabs
== sync
```rust
fn read(
    &self,
    query: Option<DcbQuery>,
    backwards: bool,
    after: Option<u64>,
    limit: Option<u32>,
) -> DcbResult<Box<dyn DcbReadResponseSync + Send + 'static>>
```
== async
```rust
async fn read(
    &self,
    query: Option<DcbQuery>,
    backwards: bool,
    after: Option<u64>,
    limit: Option<u32>,
) -> DcbResult<Box<dyn DcbReadResponseAsync + Send + 'static>>
```
:::

The `read()` method can be used both for constructing decision models in a domain layer, and for projecting events into
materialized views in CQRS. An optional [`DcbQuery`](#query) can be provided to select by tags and types.

### Parameters

| Name        | Type                             | Description                                                                 |
|-------------|----------------------------------|-----------------------------------------------------------------------------|
| `query`     | `Option<`[`DcbQuery`](#query)`>` | Optional structured query to filter events (by tags, event types, etc).     |
| `backwards` | `bool`                           | If `true` events will be read backwards.                                    |
| `after`     | `Option<u64>`                    | Read events after this sequence number, or before if `backwards` is `true`. |
| `limit`     | `Option<u32>`                    | Optional cap on the number of events to retrieve.                           |


### Return Value

Returns a "read response" instance from which [`DcbSequencedEvent`](#sequenced-event) instances can be obtained.

The response's `head()` method will return a sequence number that is "safe" for use as an `after` value in append
conditions, according to these rules:

* Read everything: `head()` returns the position of the last recorded event in the database.
* Read forwards using an `after` value: `head()` returns `None`.
* Read forwards with a `limit`: `head()` returns the position of the last recorded event received from the server.
* Read backwards with a `limit`: `head()` returns `None`.
* Read backwards using an `after` value: `head()` returns the position before the given value.

## Subscribing

The `subscribe()` method returns recorded events from an UmaDB server, and delivers new events as they arrive.

::: tabs
== sync
```rust
fn subscribe(
    &self,
    query: Option<DcbQuery>,
    after: Option<u64>,
) -> DcbResult<Box<dyn DcbSubscriptionSync + Send + 'static>>
```
== async
```rust
async fn subscribe(
    &self,
    query: Option<DcbQuery>,
    after: Option<u64>,
) -> DcbResult<Box<dyn DcbSubscriptionAsync + Send + 'static>>
```
:::

The `subscribe()` method can be used for projecting events into materialized views in CQRS. An optional
[`DcbQuery`](#query) can be provided to select by tags and types.

### Parameters

| Name        | Type                            | Description                                                                                       |
|-------------|---------------------------------|---------------------------------------------------------------------------------------------------|
| `query`     | `Option<`[`DcbQuery`](#query)`>` | Optional structured query to filter events (by tags, event types, etc).                           |
| `after`     | `Option<u64>`                   | Receive events *after* this sequence number. Only events with greater positions will be received. |


### Return Value

Returns a "subscription" instance from which [`DcbSequencedEvent`](#sequenced-event) instances can be obtained.


## Getting Head Position

The `head()` method returns the position of the last recorded event in an UmaDB server. 

::: tabs
== sync
```rust
fn head(self) -> DcbResult<Option<u64>>
```
== async
```rust
async fn head(self) -> DcbResult<Option<u64>>
```
:::

The `head()` method can be used for counting the number of recorded events in the database, or for determining the position
of the last recorded event when subscribing only to new events.

### Return Value

Returns the position (`u64`) of the last recorded event in the event store, or `None` if no events have been recorded yet.


## Getting Tracking Info

The `get_tracking_info()` method returns the last recorded position in an upstream sequence of events.

::: tabs
== sync
```rust
fn get_tracking_info(
    &self,
    source: String,
) -> DcbResult<Option<u64>>
```
== async
```rust
async fn get_tracking_info(
    &self,
    source: String,
) -> DcbResult<Option<u64>>
```
:::

The `get_tracking_info()` method can be used when starting or resuming an
event-processing component. The event-processing component will start or resume processing
upstream events after this position. The positions of processed events can be recorded
when [appending new events](#appending-events) generated by processing those upstream events.


### Parameters

| Name     | Type     | Description             |
|----------|----------|-------------------------|
| `source` | `String` | Upstream sequence name. |

### Return Value

Returns the last recorded upstream position (`u64`), or `None` if the sequence name is not found.


## Getting Server Info

The `get_server_info()` method returns version and wire protocol compatibility information from the server.

::: tabs
== sync
```rust
fn get_server_info(&self) -> DcbResult<ServerInfo>
```
== async
```rust
async fn get_server_info(&self) -> DcbResult<ServerInfo>
```
:::

When connecting, the client automatically queries `get_server_info()` to detect whether the server supports
`ReadRequest.after` (falling back to `start` on servers older than v0.8.1 that return `DcbError::NotImplemented`).

### Return Value

Returns a [`ServerInfo`](#server-info) struct containing the server's release version string and wire protocol version number.



## Checking Health

The `check_health()` method performs a unary health check against the server using the standard gRPC Health Checking protocol.

::: tabs
== sync
```rust
fn check_health(&self, service: &str) -> DcbResult<ServingStatus>
```
== async
```rust
async fn check_health(&self, service: &str) -> DcbResult<ServingStatus>
```
:::

The `check_health()` method queries the health status of the server or a specific service.

### Parameters

| Name      | Type   | Description                                                                                                                         |
|-----------|--------|-------------------------------------------------------------------------------------------------------------------------------------|
| `service` | `&str` | Service name to check. Use an empty string (`""`) for overall server health, or a fully-qualified gRPC service name (e.g. `"umadb.v1.DCB"`). |

### Return Value

Returns the current [`ServingStatus`](#serving-status) of the server or service.


## Watching Health

The `watch_health()` method opens a server-streaming health watch for the given service name.

::: tabs
== sync
```rust
fn watch_health(&self, service: &str) -> DcbResult<SyncHealthWatch>
```
== async
```rust
async fn watch_health(&self, service: &str) -> DcbResult<AsyncHealthWatch>
```
:::

The `watch_health()` method opens a stream of health status updates for the server or a specific service.
The server immediately sends the current serving status and then pushes updates whenever the status changes.
The returned [`SyncHealthWatch`](#health-watch) or [`AsyncHealthWatch`](#health-watch) is registered with the client's stream registry and will be automatically cancelled when the client is closed or dropped.

### Parameters

| Name      | Type   | Description                                                                                                                         |
|-----------|--------|-------------------------------------------------------------------------------------------------------------------------------------|
| `service` | `&str` | Service name to watch. Use an empty string (`""`) for overall server health, or a fully-qualified gRPC service name (e.g. `"umadb.v1.DCB"`). |

### Return Value

Returns a [`SyncHealthWatch`](#health-watch) or [`AsyncHealthWatch`](#health-watch) instance that yields [`ServingStatus`](#serving-status) updates.

## Event

A `DcbEvent` represents a single event either to be appended or already stored in the event log.

| Field        | Type                  | Description                                                                  |
|--------------|-----------------------|------------------------------------------------------------------------------|
| `event_type` | `String`              | The event's logical type (e.g. `"UserRegistered"`).                          |
| `tags`       | `Vec<String>`         | Tags assigned to the event (used for filtering and indexing).                |
| `data`       | `Vec<u8>`             | Binary payload associated with the event.                                    |
| `uuid`       | `Option<Uuid>`        | Unique event ID.                                                             |
| `metadata`   | `Vec<String, String>` | Key-value metadata attached to the event (e.g. provenance, correlation IDs). |

`DcbEvent` provides a builder pattern via `Default` implementation. You can use `.metadata_entry(key, value)`
to add or update individual metadata entries.

Idempotent support for append operations is activated by setting `uuid` on appended events.

The `metadata` field allows storing arbitrary string key-value pairs alongside events. This is useful for
storing provenance information, correlation IDs, causation IDs, or other contextual data that should be
preserved with the event. Metadata is stored with the event and returned unchanged when the event is read.
Each metadata key and value may be up to 65535 bytes long; appending an event with a longer key or value
fails with a validation error. Appending an event with duplicate metadata keys also fails with a validation error.

Include in:
* [Append requests](#appending-events) when writing new events to the store.

Included in:
* [`DcbSequencedEvent`](#sequenced-event) objects when the server responds to read requests.

Matched by:
* [`DcbQueryItem`](#query-item) during [`read()`](#reading-events) and [`append()`](#appending-events) operations.


## Append Condition

A `DcbAppendCondition` causes an append request to fail if events match its [`DcbQuery`](#query), optionally after
a sequence number.

| Field                  | Type                     | Description                   |
|------------------------|--------------------------|-------------------------------|
| `fail_if_events_match` | [`DcbQuery`](#query)     | Query for conflicting events. |
| `after`                | `Option<u64>`            | Sequence number.              |

Include in:
* [Append requests](#appending-events) to define optimistic concurrent control.

To implement a consistency boundary, command handlers can use the same [`DcbQuery`](#query) used when
[reading events](#reading-events) as the value of `fail_if_events_match`, and the "head" sequence
number received from the read response as the value of `after`.


## Tracking Info

A `TrackingInfo` instance indicates the source and position of an upstream event.

| Field      | Type     | Description               |
|------------|----------|---------------------------|
| `source`   | `String` | Upstream sequence name.   |
| `position` | `u64`    | Upstream sequence number. |

Include in:
* [Append requests](#appending-events) when recording the results of processing an upstream event.

Returned by:
* [`SequencedEvent`](#sequenced-event) when reading events from the store.

To implement exactly-once semantics in event-processing components, pull events from an upstream
source after the [last recorded position](#getting-tracking-info), then record the upstream positions
of upstream events along with [new state](#appending-events) that results from processing those events.
By processing events sequentially in this way, each event will be processed at least once. And by
recording tracking information along with new state, the new state will be recorded at most once.
The combination of "at least once" processing and "at most once" recording gives "exactly once"
semantics from the point of view of consumers of the recorded state.


## Query

A `DcbQuery` defines criteria for selecting events in the event store.

| Field   | Type                               | Description                                |
|---------|------------------------------------|------------------------------------------- |
| `items` | `Vec<`[`DcbQueryItem`](#query-item)`>` | A list of selection criteria (logical OR). |

A [`DcbEvent`](#event) is selected if any [`DcbQueryItem`](#query-item) matches or the `items` field is empty.

Include in:
* [Read requests](#reading-events) to select events returned by the server.
* A [`DcbAppendCondition`](#append-condition) to select conflicting events.


## Query Item

A `DcbQueryItem` defines a criterion for matching events.

| Field   | Type          | Description                       |
|---------|---------------|-----------------------------------|
| `types` | `Vec<String>` | List of event types (logical OR). |
| `tags`  | `Vec<String>` | List of tags (logical AND).       |

A `DcbQueryItem` will match a [`DcbEvent`](#event) if:
* one of its `types` matches the [`DcbEvent.event_type`](#event) or its `types` field is empty; AND
* all of its `tags` match one of the [`DcbEvent.tags`](#event) or its `tags` field is empty.


## Sequenced Event

A `DcbSequencedEvent` represents a recorded [`DcbEvent`](#event) along with its assigned sequence number.

| Field           | Type                                     | Description           |
|-----------------|------------------------------------------|-----------------------|
| `position`      | `u64`                                    | The sequence number.  |
| `event`         | [`DcbEvent`](#event)                     | The recorded event.   |
| `tracking_info` | [`Option<TrackingInfo>`](#tracking-info) | Tracking information. |

The `tracking_info` field presents tracking information given when calling [`append()`](#appending-events).

Included in:
* [Read responses](#reading-events) when the server responds to read requests.


## Server Info

A `ServerInfo` struct represents the version details returned by [`get_server_info()`](#getting-server-info).

| Field              | Type     | Description                                                              |
|--------------------|----------|--------------------------------------------------------------------------|
| `version`          | `String` | Server release version string (e.g. `"0.8.1"`).                          |
| `protocol_version` | `u32`    | Monotonically increasing wire protocol version number within `umadb.v1`. |

## Serving Status

The `ServingStatus` enum represents the health status of the server or a service returned by [`check_health()`](#checking-health) and [`watch_health()`](#watching-health).

| Variant          | Description                                                                            |
|------------------|----------------------------------------------------------------------------------------|
| `Unknown`        | The serving status is unknown.                                                         |
| `Serving`        | The server is ready to handle requests.                                                |
| `NotServing`     | The server is not ready to handle requests.                                            |
| `ServiceUnknown` | The requested service is not known, used by [`watch_health()`](#watching-health) only. |


## Health Watch

The `SyncHealthWatch` and `AsyncHealthWatch` structs provide a stream of [`ServingStatus`](#serving-status) updates.

Both structs provide the following methods:

| Method                            | Description                                                                                                     |
|-----------------------------------|-----------------------------------------------------------------------------------------------------------------|
| `next()`                          | Returns `DcbResult<Option<ServingStatus>>`, waiting for the next status update, or `None` if the stream ended. |
| `next_timeout(timeout: Duration)` | Waits up to `timeout` for the next status update. Returns `Err(DcbError::Timeout())` if timed out.             |
| `cancel()`                        | Explicitly cancels this individual health watch stream.                                                         |


## Error

The `DcbError` enum represents all errors that can occur in UmaDB.

| Variant                        | Description                                                                      |
|--------------------------------|----------------------------------------------------------------------------------|
| `TransportError(message)`      | Client-server connection failed.                                                 |
| `AuthenticationError(message)` | Client-server authentication failed.                                             |
| `IntegrityError(message)`      | Append condition failed or data integrity violated.                              |
| `InvalidArgument(message)`     | Invalid argument errors.                                                         |
| `Corruption(message)`          | Corruption detected in stored data.                                              |
| `SerializationError(message)`  | Failure to serialize data to bytes.                                              |
| `InternalError(message)`       | Unexpected internal server error.                                                |
| `CancelledByServer(message)`   | Operation or stream was cancelled by the server, for exampel when shutting down. |
| `CancelledByUser()`            | Operation or stream was cancelled by the user.                                   |
| `NotImplemented(message)`      | Requested RPC method is not implemented by the server.                           |
| `Timeout()`                    | Operation timed out.                                                             |
| `Io(error)`                    | Other errors.                                                                    |


## Result

`type DcbResult<T>` A convenience alias for results returned by the methods:

```rust
type DcbResult<T> = Result<T, DcbError>
```

All the client methods return this type, which yields either a successful result `T` or a `DcbError`.


## Examples

The examples below show how to use the Rust clients for UmaDB:

::: tabs
== sync
```rust
use umadb_client::UmaDbClient;
use umadb_dcb::{
    DcbAppendCondition, DcbError, DcbEvent, DcbEventStoreSync, DcbQuery, DcbQueryItem, TrackingInfo,
};
use uuid::Uuid;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Connect to the gRPC server
    let url = "https://localhost:50051".to_string();
    let client = UmaDbClient::new(url)
        .ca_path("server.pem".to_string()) // For self-signed server certificates.
        .api_key("umadb:example-api-key-4f7c2b1d9e5f4a038c1a".to_string())
        .connect()?;

    // Get server info
    let server_info = client.get_server_info()?;
    println!("Server info: {:?}", server_info);
        
    // Check server health
    let health_status = client.check_health("")?;
    println!("Server health status: {:?}", health_status);

    // Watch server health
    let mut health_watch = client.watch_health("")?;
    if let Some(status) = health_watch.next()? {
        println!("Watched health status: {:?}", status);
    }

    // Define a consistency boundary
    let cb = DcbQuery {
        items: vec![DcbQueryItem {
            types: vec!["example".to_string()],
            tags: vec!["tag1".to_string(), "tag2".to_string()],
        }],
    };

    // Read events for a decision model
    let mut read_response = client.read(Some(cb.clone()), false, None, None)?;

    // Build decision model
    while let Some(result) = read_response.next() {
        match result {
            Ok(event) => {
                println!(
                    "Got event at position {}: {:?}",
                    event.position, event.event
                );
            }
            Err(status) => panic!("gRPC stream error: {}", status),
        }
    }

    // Remember the last-known position
    let last_known_position = read_response.head().unwrap();
    println!("Last known position is: {:?}", last_known_position);

    // Produce new event with metadata (using builder pattern)
    let event = DcbEvent::default()
        .event_type("example")
        .tags(["tag1", "tag2"])
        .data(b"Hello, world!")
        .uuid(Uuid::new_v4())
        .metadata_entry("source", "example")
        .metadata_entry("correlation_id", Uuid::new_v4().to_string());

    // Append event in consistency boundary
    let commit_position1 = client.append(
        vec![event.clone()],
        Some(DcbAppendCondition {
            fail_if_events_match: cb.clone(),
            after: last_known_position,
        }),
        None,
    )?;
    println!("Appended event at position: {}", commit_position1);

    // Append conflicting event - expect an error
    let conflicting_event = DcbEvent::default()
        .event_type("example")
        .tags(["tag1", "tag2"])
        .data(b"Hello, world!")
        .uuid(Uuid::new_v4()); // different UUID
    let conflicting_result = client.append(
        vec![conflicting_event],
        Some(DcbAppendCondition {
            fail_if_events_match: cb.clone(),
            after: last_known_position,
        }),
        None,
    );

    // Expect an integrity error
    match conflicting_result {
        Err(DcbError::IntegrityError(integrity_error)) => {
            println!("Conflicting event was rejected: {:?}", integrity_error);
        }
        other => panic!("Expected IntegrityError, got {:?}", other),
    }

    // Conditional appends with event UUIDs are idempotent.
    println!(
        "Retrying to append event at position: {:?}",
        last_known_position
    );
    let commit_position2 = client.append(
        vec![event.clone()],
        Some(DcbAppendCondition {
            fail_if_events_match: cb.clone(),
            after: last_known_position,
        }),
        None,
    )?;

    if commit_position1 == commit_position2 {
        println!(
            "Append method returned same commit position: {}",
            commit_position2
        );
    } else {
        panic!("Expected idempotent retry!")
    }

    // Subscribe to all events for a projection
    let mut subscription = client.subscribe(None, None)?;

    // Build an up-to-date view
    while let Some(result) = subscription.next() {
        match result {
            Ok(ev) => {
                println!("Processing event at {}: {:?}", ev.position, ev.event);
                if ev.position == commit_position2 {
                    println!("Projection has processed new event!");
                    break;
                }
            }
            Err(status) => panic!("gRPC stream error: {}", status),
        }
    }

    // Track an upstream position
    let upstream_position = client.get_tracking_info("upstream")?;
    let next_upstream_position = upstream_position.unwrap_or(0) + 1;
    println!("Next upstream position: {next_upstream_position}");
    client.append(
        vec![],
        None,
        Some(TrackingInfo {
            source: "upstream".to_string(),
            position: next_upstream_position,
        }),
    )?;
    assert_eq!(
        next_upstream_position,
        client.get_tracking_info("upstream")?.unwrap()
    );
    println!("Upstream position tracked okay!");

    // Try recording the same upstream position
    let conflicting_result = client.append(
        vec![],
        None,
        Some(TrackingInfo {
            source: "upstream".to_string(),
            position: next_upstream_position,
        }),
    );

    // Expect an integrity error
    match conflicting_result {
        Err(DcbError::IntegrityError(integrity_error)) => {
            println!(
                "Conflicting upstream position was rejected: {:?}",
                integrity_error
            );
        }
        other => panic!("Expected IntegrityError, got {:?}", other),
    }

    Ok(())
}
```
== async
```rust
use futures::StreamExt;
use umadb_client::UmaDbClient;
use umadb_dcb::{
    DcbAppendCondition, DcbError, DcbEvent, DcbEventStoreAsync, DcbQuery, DcbQueryItem,
    TrackingInfo,
};
use uuid::Uuid;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Connect to the gRPC server
    let url = "https://localhost:50051".to_string();
    let client = UmaDbClient::new(url)
        .ca_path("server.pem".to_string()) // For self-signed server certificates.
        .api_key("umadb:example-api-key-4f7c2b1d9e5f4a038c1a".to_string())
        .connect_async()
        .await?;

    // Get server info
    let server_info = client.get_server_info().await?;
    println!("Server info: {:?}", server_info);
        
    // Check server health
    let health_status = client.check_health("").await?;
    println!("Server health status: {:?}", health_status);

    // Watch server health
    let mut health_watch = client.watch_health("").await?;
    if let Some(status) = health_watch.next().await? {
        println!("Watched health status: {:?}", status);
    }

    // Define a consistency boundary
    let cb = DcbQuery {
        items: vec![DcbQueryItem {
            types: vec!["example".to_string()],
            tags: vec!["tag1".to_string(), "tag2".to_string()],
        }],
    };

    // Read events for a decision model
    let mut read_response = client.read(Some(cb.clone()), false, None, None).await?;

    // Build decision model
    while let Some(result) = read_response.next().await {
        match result {
            Ok(event) => {
                println!(
                    "Got event at position {}: {:?}",
                    event.position, event.event
                );
            }
            Err(status) => panic!("gRPC stream error: {}", status),
        }
    }

    // Remember the last-known position
    let last_known_position = read_response.head().await?;
    println!("Last known position is: {:?}", last_known_position);

    // Produce new event with metadata (using builder pattern)
    let event = DcbEvent::default()
        .event_type("example")
        .tags(["tag1", "tag2"])
        .data(b"Hello, world!")
        .uuid(Uuid::new_v4())
        .metadata_entry("source", "example")
        .metadata_entry("correlation_id", Uuid::new_v4().to_string());

    // Append event in consistency boundary
    let commit_position1 = client
        .append(
            vec![event.clone()],
            Some(DcbAppendCondition {
                fail_if_events_match: cb.clone(),
                after: last_known_position,
            }),
            None,
        )
        .await?;
    println!("Appended event at position: {}", commit_position1);

    // Append conflicting event - expect an error
    let conflicting_event = DcbEvent::default()
        .event_type("example")
        .tags(["tag1", "tag2"])
        .data(b"Hello, world!")
        .uuid(Uuid::new_v4()); // different UUID
    let conflicting_result = client
        .append(
            vec![conflicting_event.clone()],
            Some(DcbAppendCondition {
                fail_if_events_match: cb.clone(),
                after: last_known_position,
            }),
            None,
        )
        .await;

    // Expect an integrity error
    match conflicting_result {
        Err(DcbError::IntegrityError(integrity_error)) => {
            println!("Conflicting event was rejected: {:?}", integrity_error);
        }
        other => panic!("Expected IntegrityError, got {:?}", other),
    }

    // Conditional appends with event UUIDs are idempotent.
    println!(
        "Retrying to append event at position: {:?}",
        last_known_position
    );
    let commit_position2 = client
        .append(
            vec![event.clone()],
            Some(DcbAppendCondition {
                fail_if_events_match: cb.clone(),
                after: last_known_position,
            }),
            None,
        )
        .await?;

    if commit_position1 == commit_position2 {
        println!(
            "Append method returned same commit position: {}",
            commit_position2
        );
    } else {
        panic!("Expected idempotent retry!")
    }

    // Subscribe to all events for a projection
    let mut subscription = client.subscribe(None, None).await?;

    // Build an up-to-date view
    while let Some(result) = subscription.next().await {
        match result {
            Ok(ev) => {
                println!("Processing event at {}: {:?}", ev.position, ev.event);
                if ev.position == commit_position2 {
                    println!("Projection has processed new event!");
                    break;
                }
            }
            Err(status) => panic!("gRPC stream error: {}", status),
        }
    }

    // Track an upstream position
    let upstream_position = client.get_tracking_info("upstream").await?;
    let next_upstream_position = upstream_position.unwrap_or(0) + 1;
    println!("Next upstream position: {next_upstream_position}");
    client
        .append(
            vec![],
            None,
            Some(TrackingInfo {
                source: "upstream".to_string(),
                position: next_upstream_position,
            }),
        )
        .await?;
    assert_eq!(
        next_upstream_position,
        client.get_tracking_info("upstream").await?.unwrap()
    );
    println!("Upstream position tracked okay!");

    // Try recording the same upstream position
    let conflicting_result = client
        .append(
            vec![],
            None,
            Some(TrackingInfo {
                source: "upstream".to_string(),
                position: next_upstream_position,
            }),
        )
        .await;

    // Expect an integrity error
    match conflicting_result {
        Err(DcbError::IntegrityError(integrity_error)) => {
            println!(
                "Conflicting upstream position was rejected: {:?}",
                integrity_error
            );
        }
        other => panic!("Expected IntegrityError, got {:?}", other),
    }

    Ok(())
}
```
:::

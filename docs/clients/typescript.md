---
head:
  - - meta
    - name: description
      content: How to use UmaDB with TypeScript and Node.js
  - - meta
    - name: keywords
      content: UmaDB, client, TypeScript, Node.js, JavaScript
---
# TypeScript / Node.js Client for UmaDB

The npm package [`umadb`](https://www.npmjs.com/package/umadb) provides a Rust-powered UmaDB server and an
asynchronous client for reading and appending events to UmaDB over its [gRPC API](../grpc-api.md) using
[Rust-powered bindings](./rust) via [NAPI-RS](https://napi.rs/). Requires Node.js >= 20.

It is adapted into [Emmett](https://event-driven-io.github.io/emmett/)
via the [@umadb/emmett](https://www.npmjs.com/@umadb/emmett) package.

## Installation

Add [`umadb`](https://www.npmjs.com/package/umadb) to your project:

::: tabs
== npm
```bash
npm install umadb
```
== pnpm
```bash
pnpm add umadb
```
== yarn
```bash
yarn add umadb
```
:::

## Running the UmaDB Server

The `umadb` package also bundles the Rust-powered UmaDB server as a CLI command.

::: tabs
== npx
```bash
npx umadb
```
== installed CLI
```bash
umadb
```
:::

The [Command Line Interface](../cli) guide explains configuration options and TLS setup.

## Testing

The `umadb/testing` subpath export includes helpers for running isolated tests against a temporary UmaDB server. Each helper starts a fresh server on an ephemeral port using a temporary database directory and shuts it down automatically when the test finishes.

* **`withUmaDbClient(fn)`** — starts a temporary server, connects a `Client`, runs `fn(client, url)`, and cleans up automatically.
* **`EmbeddedServer.start(config)`** — starts an embedded server directly (supports `await using` via `AsyncDisposable`).

```typescript
import { describe, expect, it } from 'vitest';
import { withUmaDbClient } from 'umadb/testing';

const enc = new TextEncoder();

describe('UmaDB', () => {
  it('appends and reads events', async () => {
    await withUmaDbClient(async (client) => {
      const position = await client.append([
        {
          eventType: 'UserCreated',
          data: enc.encode('user data'),
          tags: ['user:123'],
        },
      ]);

      const { events } = await client.readWithHead();
      expect(events).toHaveLength(1);
      expect(events[0].position).toBe(position);
    });
  });
});
```

## Connecting to UmaDB

Use `Client.connect()` as the main entry point for connecting to an UmaDB server.

```typescript
Client.connect(url: string, options?: ClientOptions): Promise<Client>
```

### Parameters

| Name                | Type     | Description                                                                                                                                             |
|---------------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| `url`               | `string` | Required connection string. If the argument starts with `https` or `grpcs`, a secure TLS channel is created; otherwise an insecure channel is used.     |
| `options.caPath`    | `string` | Optional path to a PEM-encoded root/CA certificate for TLS connections (useful for self-signed servers).                                                |
| `options.tlsDomain` | `string` | Optional override of the domain name used for TLS certificate verification and SNI.                                                                     |
| `options.apiKey`    | `string` | Optional API key used for authenticating with the server.                                                                                               |
| `options.batchSize` | `number` | Optional hint for how many events to buffer per batch when reading. The server may cap this; a sensible default is used if unset.                       |

### Connection Examples

```typescript
import { Client } from 'umadb';

// Without TLS (insecure connection)
const client = await Client.connect('http://localhost:50051');

// With batch size hint (insecure connection)
const batchedClient = await Client.connect('[http://example.com:50051](http://example.com:50051)', {
  batchSize: 1000,
});

// With TLS (system CAs)
const tlsClient = await Client.connect('[https://example.com:50051](https://example.com:50051)');

// With TLS (system CAs) + API key
const authedTlsClient = await Client.connect('[https://example.com:50051](https://example.com:50051)', {
  apiKey: 'umadb:example-api-key-4f7c2b1d9e5f4a038c1a',
});

// With TLS (self-signed)
const selfSignedClient = await Client.connect('https://localhost:50051', {
  caPath: 'server.pem',
});

// With TLS (self-signed) + API key + batch size hint
const fullClient = await Client.connect('[https://example.com:50051](https://example.com:50051)', {
  caPath: 'server.pem',
  apiKey: 'umadb:example-api-key-4f7c2b1d9e5f4a038c1a',
  batchSize: 1000,
});
```

Call `client.close()` when you are done with the client.

## Appending Events

The `client.append()` method writes new events to an UmaDB server.

```typescript
append(
  events: EventInput[],
  options?: {
    condition?: AppendCondition;
    trackingInfo?: TrackingInfoInput;
  },
): Promise<bigint>
```

The `client.append()` method appends new [`EventInput`](#event) objects to UmaDB atomically, with an optional
append condition and optional tracking information. Events are written in order.

Conditional appends with event UUIDs are idempotent. The server does not enforce uniqueness of event IDs.

### Parameters

| Name                   | Type                                         | Description                                                                        |
|------------------------|----------------------------------------------|------------------------------------------------------------------------------------|
| `events`               | [`EventInput`](#event)`[]`                   | The list of events to append. Each includes an event type, tags, and data payload. |
| `options.condition`    | [`AppendCondition`](#append-condition)       | Optional append condition to ensure no conflicting writes occur.                   |
| `options.trackingInfo` | [`TrackingInfoInput`](#tracking-info)        | Optional tracking information – for event-processing components only.              |

### Return Value

Returns the sequence number (`bigint`) of the last successfully appended event from this operation. This
value can be used to wait for downstream event-processing components in a CQRS system to become up-to-date.

### Example

```typescript
import { randomUUID } from 'node:crypto';
import { Client, IntegrityError } from 'umadb';

const enc = new TextEncoder();
const client = await Client.connect('http://localhost:50051');

// Produce a new event with a UUID (for idempotent retries) and metadata
const newEvent = {
  eventType: 'example',
  tags: ['tag1', 'tag2'],
  data: enc.encode('Hello, world!'),
  uuid: randomUUID(),
  metadata: {
    source: 'example',
    correlation_id: randomUUID(),
  },
};

// Define a consistency boundary (same query you use while reading)
const consistencyBoundary = {
  items: [{ types: ['example'], tags: ['tag1', 'tag2'] }],
};

// Define an append condition, fails if events match after last known position
const condition = {
  failIfEventsMatch: consistencyBoundary,
  after: await client.head(),
};

// Append new events with append condition
const position1 = await client.append([newEvent], { condition });
console.log('Appended at:', position1);

// Idempotent operation: retry with same event UUID and condition
const position1Retry = await client.append([newEvent], { condition });
console.assert(position1 === position1Retry);
console.log('Idempotent retry position:', position1Retry);

// Conflicting events throw IntegrityError
try {
  await client.append(
    [
      {
        eventType: 'example',
        tags: ['tag1', 'tag2'],
        data: enc.encode('Hello, world!'),
        uuid: randomUUID(), // <-- different event ID
      },
    ],
    { condition },
  );
} catch (err) {
  if (err instanceof IntegrityError) {
    console.log('Conflicting event was rejected:', err.message);
  }
}
```

## Reading Events

The `client.read()` method returns recorded events from an UmaDB server.

```typescript
read(options?: ReadOptions): Promise<ReadResponse>
```

The `client.read()` method can be used both for constructing decision models in a domain layer, and for projecting events into
materialized views in CQRS. An optional [`Query`](#query) can be provided to select by tags and types.

### Parameters

| Name                | Type                                | Description                                                                 |
|---------------------|-------------------------------------|-----------------------------------------------------------------------------|
| `options.query`     | [`Query`](#query)                   | Optional structured query to filter events (by tags, event types, etc).     |
| `options.backwards` | `boolean`                           | If `true`, events will be read backwards.                                   |
| `options.after`     | `bigint \| number \| null`          | Read events after this sequence number, or before if `backwards` is `true`. |
| `options.limit`     | `number`                            | Optional cap on the number of events to retrieve.                           |

### Return Value

Returns a `ReadResponse` (`AsyncIterable<`[`SequencedEvent`](#sequenced-event)`>` & `AsyncDisposable`) with
`collect()`, `nextBatch()`, `nextBatchTimeout(timeoutMs)`, `head()`, and `cancel()`.

The response's `await resp.head()` method returns a sequence number (`bigint | null`) that is "safe" for use as an
`after` value in append conditions, according to these rules:

* Read everything: `head()` returns the position of the last recorded event in the database.
* Read forwards using an `after` value: `head()` returns `null`.
* Read forwards with a `limit`: `head()` returns the position of the last recorded event received from the server.
* Read backwards with a `limit`: `head()` returns `null`.
* Read backwards using an `after` value: `head()` returns the position before the given value.

You can also use `await client.readWithHead(options)` to collect all matching events and the head position in a single call.

### Example

```typescript
import { Client } from 'umadb';

const client = await Client.connect('http://localhost:50051');

// Select by type(s) and tag(s)
const query = {
  items: [{ types: ['example'], tags: ['tag1', 'tag2'] }],
};

await using resp = await client.read({ query });
for await (const item of resp) {
  console.log(`Read sequenced event: ${item.position}:`, item.event);
}

const lastKnown = await resp.head();
console.log('Last known position:', lastKnown);
```

## Subscribing

The `client.subscribe()` method returns recorded events from an UmaDB server, and delivers new events as they arrive.

```typescript
subscribe(options?: SubscribeOptions): Promise<Subscription>
```

The `client.subscribe()` method can be used for projecting events into materialized views in CQRS. An optional
[`Query`](#query) can be provided to select by tags and types.

### Parameters

| Name            | Type                       | Description                                                                                      |
|-----------------|----------------------------|--------------------------------------------------------------------------------------------------|
| `options.query` | [`Query`](#query)          | Optional structured query to filter events (by tags, event types, etc).                          |
| `options.after` | `bigint \| number \| null` | Receive events *after* this sequence number. Only events with greater positions will be received.|

### Return Value

Returns a `Subscription` (`AsyncIterable<`[`SequencedEvent`](#sequenced-event)`>` & `AsyncDisposable`) with
`nextBatch()`, `nextBatchTimeout(timeoutMs)`, and `cancel()`.

### Example

```typescript
import { Client } from 'umadb';

const client = await Client.connect('http://localhost:50051');

// Filter by type(s) and tag(s)
const query = {
  items: [{ types: ['example'], tags: ['tag1', 'tag2'] }],
};

// Subscribe to sequenced events
await using sub = await client.subscribe({ query });
for await (const item of sub) {
  console.log('Received:', item.position, item.event);
  // Break infinite loop (stream is cancelled automatically)
  break;
}
```

## Getting Head Position

The `client.head()` method returns the position of the last event recorded in an UmaDB server.

```typescript
head(): Promise<bigint | null>
```

The `client.head()` method can be used for counting the number of recorded events in the database, or for determining the position
of the last recorded event when subscribing only to new events.

### Return Value

Returns the position (`bigint`) of the last recorded event in the event store, or `null` if no events have been recorded yet.

## Getting Tracking Info

The `client.getTrackingInfo()` method returns the position after which to subscribe to events in an upstream sequence.

```typescript
getTrackingInfo(source: string): Promise<bigint | null>
```

The `client.getTrackingInfo()` method can be used when starting or resuming an event-processing component.
The positions of processed events can be recorded when [appending new events](#appending-events) generated by
processing those upstream events.

### Parameters

| Name     | Type     | Description             |
|----------|----------|-------------------------|
| `source` | `string` | Upstream sequence name. |

### Return Value

Returns the last recorded upstream position (`bigint`), or `null` if the sequence name is not found.

## Getting Server Info

The `client.getServerInfo()` method returns version and wire protocol compatibility information from the server.

```typescript
getServerInfo(): Promise<ServerInfo>
```

### Return Value

Returns a [`ServerInfo`](#server-info) object containing the server's release version string and wire protocol version number.

### Example

```typescript
import { Client } from 'umadb';

const client = await Client.connect('http://localhost:50051');

const info = await client.getServerInfo();
console.log('Server version:', info.version);
console.log('Protocol version:', info.protocolVersion);
```

## Checking Health

The `client.checkHealth()` method performs a unary health check against the server using the standard gRPC Health Checking protocol.

```typescript
checkHealth(service?: string): Promise<ServingStatus>
```

### Parameters

| Name      | Type     | Description                                                                                                                                              |
|-----------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `service` | `string` | Optional service name to check (default `""`). Use an empty string for overall server health, or a fully-qualified gRPC service name (e.g. `"umadb.v1.DCB"`). |

### Return Value

Returns the current [`ServingStatus`](#serving-status) of the server or service.

### Example

```typescript
import { Client, ServingStatus } from 'umadb';

const client = await Client.connect('http://localhost:50051');

// Check overall server health
const status = await client.checkHealth();
console.assert(status === ServingStatus.Serving);
console.log('Overall server health:', status);

// Check health of a specific service
const dcbStatus = await client.checkHealth('umadb.v1.DCB');
console.log('DCB service health:', dcbStatus);
```

## Watching Health

The `client.watchHealth()` method opens a server-streaming health watch for the given service name.

```typescript
watchHealth(service?: string): Promise<HealthWatch>
```

The server immediately sends the current serving status and then pushes updates whenever the status changes.
The returned [`HealthWatch`](#health-watch) async iterable yields status updates until cancelled or the stream ends.

### Parameters

| Name      | Type     | Description                                                                                                                                              |
|-----------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `service` | `string` | Optional service name to watch (default `""`). Use an empty string for overall server health, or a fully-qualified gRPC service name (e.g. `"umadb.v1.DCB"`). |

### Return Value

Returns a [`HealthWatch`](#health-watch) async iterable over [`ServingStatus`](#serving-status) values.

### Example

```typescript
import { Client, ServingStatus, TransportError } from 'umadb';

const client = await Client.connect('http://localhost:50051');

try {
  await using watch = await client.watchHealth();
  for await (const status of watch) {
    if (status === ServingStatus.Serving) {
      console.log('Server is ready to handle requests');
    } else if (status === ServingStatus.NotServing) {
      console.log('Server is shutting down');
    }
  }
  console.log('Server shut down gracefully');
} catch (err) {
  if (err instanceof TransportError) {
    console.log('Lost connection to the server abruptly!');
  }
}
```

## Event

An `EventInput` represents a single event to be appended; recorded events returned in [`SequencedEvent`](#sequenced-event) have the same fields with `data` as `Uint8Array`, `tags` as `string[]`, and `metadata` as `Record<string, string>`.

| Field       | Type                     | Description                                                                  |
|-------------|--------------------------|------------------------------------------------------------------------------|
| `eventType` | `string`                 | The event's logical type (e.g. `"UserRegistered"`).                          |
| `data`      | `Uint8Array \| Buffer`   | Binary payload associated with the event.                                    |
| `tags`      | `string[]`               | Optional tags assigned to the event (used for filtering and indexing).       |
| `uuid`      | `string`                 | Optional unique event ID (activates idempotent append).                      |
| `metadata`  | `Record<string, string>` | Optional string key/value pairs stored alongside the event.                  |

`eventType`, each tag in `tags`, and each metadata key/value may be up to 65,535 bytes long; exceeding this throws a `TypeError`.

Include in:
* [Append requests](#appending-events) when writing new events to the store.

Included in:
* [`SequencedEvent`](#sequenced-event) objects when the server responds to read requests.

Matched by:
* [`QueryItem`](#query-item) during [`read()`](#reading-events) and [`append()`](#appending-events) operations.

## Append Condition

An `AppendCondition` causes an append request to fail if events match its [`Query`](#query), optionally after
a sequence number.

| Field               | Type                       | Description                   |
|---------------------|----------------------------|-------------------------------|
| `failIfEventsMatch` | [`Query`](#query)          | Query for conflicting events. |
| `after`             | `bigint \| number \| null` | Optional sequence number.     |

Include in:
* [Append requests](#appending-events) to define optimistic concurrency control.

To implement a consistency boundary, command handlers can use the same [`Query`](#query) used when
[reading events](#reading-events) as `failIfEventsMatch`, and the "head" sequence number received from the
read response as `after`.

## Tracking Info

A `TrackingInfoInput` / `TrackingInfoOutput` object indicates the source and position of an upstream event.

| Field      | Type                                    | Description               |
|------------|-----------------------------------------|---------------------------|
| `source`   | `string`                                | Upstream sequence name.   |
| `position` | `bigint \| number` (`bigint` on output) | Upstream sequence number. |

Include in:
* [Append requests](#appending-events) when recording the results of processing an upstream event.

Returned by:
* [`SequencedEvent`](#sequenced-event) when reading events from the store.

## Query

A `Query` defines criteria for selecting events in the event store.

| Field   | Type                             | Description                                |
|---------|----------------------------------|--------------------------------------------|
| `items` | [`QueryItem`](#query-item)`[]`   | A list of selection criteria (logical OR). |

An [`Event`](#event) is selected if any [`QueryItem`](#query-item) matches or `items` is empty.

Include in:
* [Read requests](#reading-events) to select events returned by the server.
* An [`AppendCondition`](#append-condition) to select conflicting events.

## Query Item

A `QueryItem` defines a criterion for matching events.

| Field   | Type       | Description                       |
|---------|------------|-----------------------------------|
| `types` | `string[]` | Optional list of event types (logical OR). |
| `tags`  | `string[]` | Optional list of tags (logical AND).       |

A `QueryItem` matches an [`Event`](#event) if:
* one of its `types` matches `event.eventType` or `types` is empty/omitted; AND
* all of its `tags` match one of `event.tags` or `tags` is empty/omitted.

## Sequenced Event

A `SequencedEvent` represents a recorded [`Event`](#event) along with its assigned sequence number.

| Field          | Type                                     | Description                          |
|----------------|------------------------------------------|--------------------------------------|
| `position`     | `bigint`                                 | The sequence number.                 |
| `event`        | [`Event`](#event)                        | The recorded event.                  |
| `trackingInfo` | [`TrackingInfoOutput`](#tracking-info)   | Optional upstream tracking metadata. |

Included in:
* [Read responses](#reading-events) and [subscriptions](#subscribing) when the server delivers events.

## Server Info

A `ServerInfo` object represents the version details returned by [`getServerInfo()`](#getting-server-info).

| Field             | Type     | Description                                                              |
|-------------------|----------|--------------------------------------------------------------------------|
| `version`         | `string` | Server release version string (e.g. `"0.8.6"`).                          |
| `protocolVersion` | `number` | Monotonically increasing wire protocol version number within `umadb.v1`. |

## Serving Status

`ServingStatus` represents the health status of the server or a service returned by [`checkHealth()`](#checking-health) and [`watchHealth()`](#watching-health).

| Value                          | Description                                                                            |
|--------------------------------|----------------------------------------------------------------------------------------|
| `ServingStatus.Unknown`        | The serving status is unknown.                                                         |
| `ServingStatus.Serving`        | The server is ready to handle requests.                                                |
| `ServingStatus.NotServing`     | The server is not ready to handle requests.                                            |
| `ServingStatus.ServiceUnknown` | The requested service is not known, used by [`watchHealth()`](#watching-health) only.  |

## Health Watch

A `HealthWatch` (`AsyncIterable<`[`ServingStatus`](#serving-status)`>` & `AsyncDisposable`) provides a stream of [`ServingStatus`](#serving-status) updates.

| Method                   | Description                                                                                                       |
|--------------------------|-------------------------------------------------------------------------------------------------------------------|
| `[Symbol.asyncIterator]` | Yields [`ServingStatus`](#serving-status) updates via `for await (...)` until the stream ends or is cancelled.    |
| `nextTimeout(timeoutMs)` | Waits up to `timeoutMs` milliseconds for the next status update, throwing `TimeoutError` on timeout.              |
| `cancel()`               | Explicitly cancels this individual health watch stream.                                                           |

## Error Handling

All UmaDB client errors extend `UmaDbError`:

- Integrity/condition failure: `IntegrityError`
- Transport/connection errors: `TransportError`
- Authentication failures: `AuthenticationError`
- Stream cancelled by user: `CancelledByUserError`
- Stream cancelled by server: `CancelledByServerError`
- Stream batch/watch timeout: `TimeoutError`
- Invalid argument errors: `TypeError`
- Other errors: `UmaDbError`

## Complete Example

```typescript
import { randomUUID } from 'node:crypto';
import { Client, IntegrityError } from 'umadb';

const enc = new TextEncoder();
const client = await Client.connect('http://localhost:50051');

// Define a consistency boundary
const consistencyBoundary = {
  items: [{ types: ['example'], tags: ['tag1', 'tag2'] }],
};

// Read events for a decision model
const { events, head: lastKnown } = await client.readWithHead({
  query: consistencyBoundary,
});
for (const result of events) {
  console.log(`Got event at position ${result.position}:`, result.event);
}
console.log('Last known position is:', lastKnown);

// Create an event with a UUID and metadata
const event = {
  eventType: 'example',
  tags: ['tag1', 'tag2'],
  data: enc.encode('Hello, world!'),
  uuid: randomUUID(),
  metadata: {
    source: 'example',
    correlation_id: randomUUID(),
  },
};

// Append event within the consistency boundary
const condition = {
  failIfEventsMatch: consistencyBoundary,
  after: lastKnown,
};
const commitPosition1 = await client.append([event], { condition });
console.log('Appended event at position:', commitPosition1);

// Append conflicting event — expect an error
try {
  await client.append(
    [
      {
        eventType: 'example',
        tags: ['tag1', 'tag2'],
        data: enc.encode('Hello, world!'),
        uuid: randomUUID(), // different UUID
      },
    ],
    { condition },
  );
} catch (err) {
  if (err instanceof IntegrityError) {
    console.log('Conflicting event was rejected:', err.message);
  }
}

// Idempotent retry — same event ID and condition
const commitPosition2 = await client.append([event], { condition });
console.assert(commitPosition1 === commitPosition2);
console.log('Append returned same commit position:', commitPosition2);

client.close();
```

## Example with Tracking

```typescript
import { randomUUID } from 'node:crypto';
import { Client, IntegrityError } from 'umadb';

const enc = new TextEncoder();
const client = await Client.connect('http://localhost:50051');

// Get last processed upstream event position
const lastProcessed = await client.getTrackingInfo('upstream');
const nextUpstreamPosition = 1n + (lastProcessed ?? 0n);
const trackingInfo = { source: 'upstream', position: nextUpstreamPosition };

// Define a consistency boundary and read current state
const consistencyBoundary = {
  items: [{ types: ['example'], tags: ['tag1', 'tag2'] }],
};
const { head: lastKnown } = await client.readWithHead({
  query: consistencyBoundary,
});

const event = {
  eventType: 'example',
  tags: ['tag1', 'tag2'],
  data: enc.encode('Hello, world!'),
  uuid: randomUUID(),
};

const condition = { failIfEventsMatch: consistencyBoundary, after: lastKnown };
const pos1 = await client.append([event], { condition, trackingInfo });

// Idempotent retry returns identical position
const pos2 = await client.append([event], { condition, trackingInfo });
console.assert(pos1 === pos2);
console.assert((await client.getTrackingInfo('upstream')) === trackingInfo.position);

// Unconditional append with conflicting tracking info throws IntegrityError
try {
  await client.append(
    [
      {
        eventType: 'example',
        tags: ['tag1', 'tag2'],
        data: enc.encode('Hello, world!'),
        uuid: randomUUID(),
      },
    ],
    { trackingInfo },
  );
} catch (err) {
  if (err instanceof IntegrityError) {
    console.log('Conflicting tracking info rejected:', err.message);
  }
}

client.close();
```

## Example with Health Checking

```typescript
import { Client, ServingStatus, TransportError } from 'umadb';

const client = await Client.connect('http://localhost:50051');

// Check overall server health
try {
  const status = await client.checkHealth();
  console.log('Overall server health:', status);
  if (status === ServingStatus.Serving) {
    console.log('Server is ready to accept requests');
  }
} catch (err) {
  if (err instanceof TransportError) {
    console.log('Failed to reach server:', err.message);
  }
}

// Check health of a specific service
const dcbStatus = await client.checkHealth('umadb.v1.DCB');
console.log('DCB service health:', dcbStatus);

// Stream health updates using watchHealth()
await using watch = await client.watchHealth();
for await (const status of watch) {
  console.log('Health update received:', status);
  break;
}

client.close();
```

## Notes

- Event sequence positions are returned as `bigint` to preserve full 64-bit unsigned integer precision; inputs such as `after` and `trackingInfo.position` accept either `bigint` or a safe non-negative `number`.
- Event data is binary (`Uint8Array`). Use a consistent serialization (e.g., JSON via `TextEncoder`/`TextDecoder`, protobuf, or msgpack) for your domain.
- API keys must match the server configuration.
- For TLS with self-signed certs, pass `caPath` with your root/CA certificate.
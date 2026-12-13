---
title: Introduction
head:
  - - meta
    - name: description
      content: High-performance open-source event store for Dynamic Consistency Boundaries
  - - meta
    - name: keywords
      content: UmaDB, event store, DCB, append-only, real-time, event sourcing, event-driven, database
---

![UmaDB logo](/images/UmaDB-brand-figure-torso-and-lettering.png)

## Podcast Episode

<video controls="controls" src="./public/podcast/episode-1-2026-01-31/umadb-podcast-episode-1-full.mp4" />


## What is UmaDB?

UmaDB is a specialist open-source event store built for Dynamic Consistency Boundaries.

UmaDB supports event sourcing and event-driven architectures where consistency rules can adapt dynamically to
business needs, rather than being hardwired into the database.

UmaDB directly implements the [independent specification](https://dcb.events/specification/) for
Dynamic Consistency Boundaries created by Bastian Waidelich, Sara Pellegrini,
and Paul Grimshaw.

UmaDB stores events in an append-only sequence, indexed by monotonically increasing gapless positions,
and can be tagged for fast, precise filtering.

UmaDB offers:

* **High-performance concurrency** with non-blocking reads and writes
* **Optimistic concurrency control** to prevent simultaneous write conflicts
* **Dynamic business-rule enforcement** via query-driven append conditions
* **Real-time subscriptions** with seamless catch-up and continuous delivery
* **OSI-approved permissive open-source licenses** (MIT and Apache License 2.0)

UmaDB makes new events fully durable before acknowledgements are returned to clients.

## Getting Started

Get started by [installing UmaDB](./install) or using the [Docker image](./docker).

Then try out one of the clients:
* [Python client](./clients/python)
* [Java client](./clients/java)
* [.NET clients](./clients/dotnet/index)
* [TypeScript client](./clients/typescript)
* [Rust client](./clients/rust)
* [Elixir client](./clients/elixir)
* [PHP client](./clients/php)



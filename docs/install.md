---
head:
  - - meta
    - name: description
      content: How to install the UmaDB server, CLI, and client packages
  - - meta
    - name: keywords
      content: download, downloads, install, UmaDB, linux, macOS, Cargo, npm, TypeScript, Python, Docker
---
# Install Guide

Install and run UmaDB depending on your stack and how you plan to run the server.

The [Command Line Interface](./cli) guide explains configuration options and TLS setup.

## Docker

Multi-platform [Docker images](./docker) are available from Docker Hub and GitHub.

```bash
docker run --publish 50051:50051 umadb/umadb:latest
```

## Node.js / TypeScript

The [TypeScript client](./clients/typescript) package bundles the `umadb` server CLI.

```bash
npx umadb
```

## Python Package

The [Python client](./clients/python) package bundles the `umadb` server CLI.

```bash
uvx umadb
```

## Pre-built Binaries

Pre-built `umadb` binaries are available on [GitHub Releases](https://github.com/umadb-io/umadb/releases) for:

* x86_64 (AMD64)
    * Linux (glibc)
    * Linux (musl, static build)
    * macOS
    * Windows
* aarch64 (ARM64)
    * Linux (glibc)
    * Linux (musl, static build)
    * macOS

## Build with Cargo

Compile and install `umadb` directly from source via [Crates.io](https://crates.io/crates/umadb).

```bash
cargo install umadb
```

Cargo will compile UmaDB locally and place the resulting `umadb` binary in your `PATH`.

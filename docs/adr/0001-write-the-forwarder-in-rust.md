<!-- SPDX-FileCopyrightText: 2027 Alex Brandt <alunduil@gmail.com> -->
<!-- SPDX-License-Identifier: MIT -->

# Write the forwarder in Rust

- Status: Accepted
- Date: 2027-01-01

## Context and Problem Statement

The forwarder subscribes to the TrueNAS middleware API and exports job
outcome metrics and job logs over OTLP. It sends no traces. It runs as
a container on the NAS, a C3338, through the TrueNAS Apps community
train. A community-train app is a Docker Compose template that runs an
image, so the catalog places no constraint on the language.

The earlier issues assumed Python without comparing it to anything.
The language decides the project tooling, the image base, and the
client library, so it has to be settled before the first code lands.

### Requirements

- **SDK work.** The least work to export metrics and logs with an
  OpenTelemetry SDK and its OTLP exporter.
- **Checks.** Given similar SDK work, a compiled language whose
  compiler and linters give deterministic checks.

### Facts

- The [OpenTelemetry language status
  table](https://opentelemetry.io/docs/languages/), read 2027-01-01,
  lists Python metrics as Stable and logs as Development. It lists
  Rust metrics and logs as Stable. It doesn't list Haskell.
- The Rust crates `opentelemetry`, `opentelemetry_sdk`, and
  `opentelemetry-otlp` are at 0.33.1. A 0.x minor release may break
  the API.
- `hs-opentelemetry-exporter-otlp` 1.0.0.0 on Hackage has span,
  metric, and log exporters. It is community-maintained.
- The official TrueNAS client,
  [`truenas_api_client`](https://github.com/truenas/api_client), is
  Python. It isn't on PyPI and ships no type information. Rust has
  only the unofficial `truenas-core` 0.2.0. Haskell has none.
- The forwarder uses five API calls: `auth.login_ex`, `core.get_jobs`,
  the job event subscription, `rsynctask.query`, and
  `core.job_download_logs`, followed by one HTTPS download. All are
  JSON-RPC 2.0 over `wss://127.0.0.1/api/current`.

## Considered Options

- **Python.** The official client removes the API layer. Logs, the
  signal the forwarder exists for, are Development. Type checking stops
  at the untyped client, where every call returns `Any`.
- **Rust.** Metrics and logs are both Stable. The compiler, clippy, and
  rustfmt give deterministic checks, and a static binary needs only a
  minimal base image. We write the JSON-RPC client.
- **Haskell.** GHC gives deterministic checks. The OpenTelemetry
  project doesn't track the SDK, and there is no TrueNAS client.
  Static linking with GHC takes extra build work.

## Decision Outcome

Chosen option: **Rust**, because it is the only option where both
signals the forwarder sends are Stable, and it meets the checks
requirement.

### Consequences

- Good: job logs go through a Stable logs SDK.
- Good: the image is a static binary on a minimal base, which keeps
  memory use low on the C3338.
- Bad: we maintain a JSON-RPC client for the five calls above,
  including reconnection after a middleware restart.
- Bad: the OpenTelemetry crates are 0.x, so each minor update needs a
  review before it merges.

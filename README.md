# Cirujano

Find where GitHub Actions spends CI minutes and verify ways to reduce them.

[![CI](https://github.com/juan294/cirujano/actions/workflows/ci.yml/badge.svg?branch=develop&event=push)](https://github.com/juan294/cirujano/actions/workflows/ci.yml)
[![GitHub release](https://img.shields.io/github/v/release/juan294/cirujano)](https://github.com/juan294/cirujano/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CodeQL](https://github.com/juan294/cirujano/actions/workflows/codeql.yml/badge.svg?branch=develop&event=schedule)](https://github.com/juan294/cirujano/actions/workflows/codeql.yml)

Cirujano ranks workflows by billable minutes and measures supported changes before proposing them for review. It can also run jobs on Nebius runners that start when work queues and stop when idle.

<a href="https://chapa.thecreativetoken.com/u/juan294"><img src="https://chapa.thecreativetoken.com/u/juan294/badge.svg" alt="Juan González’s Chapa impact badge" width="100%" /></a>

## Get started

Find the CLI package and sample job data in the [latest release](https://github.com/juan294/cirujano/releases/latest). Use the [measurement example](docs/operator-reference.md#measurement-example) to estimate billable minutes from a GitHub Actions run. The [optimization demo](docs/demo/nemotron-optimization.md) explains which patches Cirujano can verify and how it measures results.

## Documentation

- [Operator reference](docs/operator-reference.md) for runner roles, fleet telemetry, and advisory evidence.
- [Documentation index](docs/README.md) for research, decisions, and runbooks.
- [Security policy](SECURITY.md).

<a id="contributor-setup"></a>

## Contributing

See the [contributor guide](CONTRIBUTING.md) and the [local setup commands](docs/operator-reference.md#contributor-setup).

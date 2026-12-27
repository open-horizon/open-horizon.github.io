---
copyright: Contributors to the Open Horizon project
years: 2020 - 2026
title: Exchange API
description: Exchange API overview and container image registries, tags, and architectures
lastupdated: 2026-12-12
parent: Installing Open Horizon
nav_order: 4
---

# Exchange API

Open Horizon exchange provides a discovery mechanism for Agbots to find agents. Agents use the Horizon Exchange REST APIs to register with exchange. For API details, see [Horizon Data Exchange Server and REST API](https://github.com/open-horizon/exchange-api).

## Container image registries

You can pull the Exchange container images from any of the following registries. Images are published in two base-image flavors: **Red Hat UBI 10** (`exchange-ubi`) and **Alpine Linux** (`exchange-alpine`).

- Docker Hub: [openhorizon/exchange-ubi tags](https://hub.docker.com/r/openhorizon/exchange-ubi/tags), [openhorizon/exchange-alpine tags](https://hub.docker.com/r/openhorizon/exchange-alpine/tags)
- GitHub Container Registry (GHCR): [exchange-ubi](https://github.com/open-horizon/exchange-api/pkgs/container/exchange-ubi), [exchange-alpine](https://github.com/open-horizon/exchange-api/pkgs/container/exchange-alpine)
- Quay.io: [exchange-ubi](https://quay.io/repository/open-horizon/exchange-ubi?tab=tags), [exchange-alpine](https://quay.io/repository/open-horizon/exchange-alpine?tab=tags)

## Image tags

Use the tag scheme below. `testing` always points to the latest Exchange image. A build-tagged image (for example, `2.148.0-20250903-19.28.54.672805811.UTC-testing`) pins to a specific build time.

```text
testing
     |-> major (2-testing)
               |-> minor (2.148-testing)
                          |-> patch (2.148.0-testing)
                                     |-> build (2.148.0-<timestamp>-testing)
```

## Supported architectures

The following architectures are supported for the Exchange container images:

- `arm64` (UBI, Alpine)
- `x86_64` / `amd64` (UBI, Alpine)
- `ppc64le` (UBI, Alpine)
- `riscv64` (Alpine only)
- `s390x` (UBI, Alpine)

## Notes

With Red Hat UBI 10, Red Hat changed x86_64 support from v2 to v3, which is incompatible with older hardware. For background, see [Exploring x86-64-v3 on Red Hat Enterprise Linux 10](https://developers.redhat.com/articles/2024/01/02/exploring-x86-64-v3-red-hat-enterprise-linux-10).

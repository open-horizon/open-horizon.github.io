---
copyright: Contributors to the Open Horizon project
years: 2020 - 2026
title: Multi-architecture service deployment
description: Documentation for deploying services across multiple architectures with a single deployment policy
lastupdated: 2026-12-11
nav_order: 5
parent: Using edge services
has_children: True
has_toc: False
---

# Multi-architecture service deployment

You can build and deploy a single service across multiple hardware architectures using a single deployment policy. Open Horizon uses the `openhorizon.arch` node built-in property to match services to nodes.

## Building multi-architecture containers

Build your service container to support multiple architectures from a single development machine using Docker buildx or qemu:

```bash
# Example: build for amd64, arm64, and armv7l
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7l -t myorg/my-service:1.0.0 .
```

Alternatively, use `GOARCH` with Go cross-compilation, or language-specific cross-compilers.

## Publishing to the exchange

Publish the same service version for each architecture to the Horizon exchange:

```bash
# Publish for amd64
hzn exchange service publish -O myorg -N my-service:1.0.0 -f horizon/service.definition.json --arch amd64

# Publish for arm64  
hzn exchange service publish -O myorg -N my-service:1.0.0 -f horizon/service.definition.json --arch arm64

# Publish for armv7l
hzn exchange service publish -O myorg -N my-service:1.0.0 -f horizon/service.definition.json --arch armv7l
```

Or use the `hzn dev service new` command to generate the service metadata and publish across architectures.

## Single deployment policy for all architectures

Create one deployment policy that targets all desired architectures using the `openhorizon.arch` constraint. The policy can specify the service without constraining architecture, or use a constraint like `openhorizon.arch in (amd64, arm64, armv7l)` to target specific node types.

```json
{
  "service": "myorg/my-service:1.0.0",
  "constraints": [
    "openhorizon.arch == amd64"
  ],
  "properties": {
    "key": "value"
  }
}
```

To deploy to multiple architectures, either:

1. **No architecture constraint**: The deployment policy deploys the service to all compatible nodes regardless of architecture.

2. **Multiple deployment policies**: Create separate deployment policies, each with a different architecture constraint, or use a single policy without arch constraints and rely on node policy to filter.

3. **Architecture-aware node policy**: Set `openhorizon.arch` on each node via node policy, then use a deployment policy with no arch constraint. The deployment engine matches the service to nodes whose architecture matches the service's published architecture.

## Example: Deploying a monitoring service across x86 and ARM nodes

1. Build and publish the `my-monitoring-service:1.0.0` container for `amd64`, `arm64`, and `armv7l` to the exchange.

2. Set node policy on each edge node:
   - x86 nodes: `openhorizon.arch: amd64`
   - ARM nodes: `openhorizon.arch: arm64` or `openhorizon.arch: armv7l`

3. Create a deployment policy named `multi-arch-policy` with no architecture constraint:
   ```json
   {
     "service": "myorg/my-monitoring-service:1.0.0",
     "constraints": []
   }
   ```

4. The deployment engine matches the service to all nodes whose `openhorizon.arch` property matches the published service architecture, deploying the service across x86 and ARM fleets with a single policy.

## Related topics

- [Deployment policy use cases](policy_user_cases.md) — real-world deployment policy scenarios
- [Cross-compiling](cicd_process.md#cross-compiling) — building containers for multiple architectures
- [Service built-in properties](policy_user_cases.md#service_builtins) — `openhorizon.service.url`, `openhorizon.service.version`
- [Node built-in properties](policy_user_cases.md#node_builtins) — `openhorizon.arch`

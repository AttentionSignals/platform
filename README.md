# Attention Signals Platform

**Open foundations. Independently engineered.**

Attention Signals is building an independent event-data platform for measurement, attribution, intelligence, and activation.

This repository is the public map of that platform: its event-collection foundation, source baselines, engineering principles, and ownership roadmap. We select permissively licensed open-source components and take responsibility for their maintenance, security, releases, and future development.

## Platform direction

```text
Event sources
      ↓
Collection
      ↓
Enrichment and event streams
      ↓
Storage, intelligence, and activation
```

Around this event foundation, Attention Signals is developing an API gateway and four application services:

- **Data Factory** — turns raw event data into governed, usable assets.
- **Intelligence Orchestrator** — coordinates analysis, decisioning, and intelligence workflows.
- **Automation Engine** — turns decisions into controlled actions.
- **Intelligence Serving Layer** — delivers intelligence to products, partners, and customer experiences.

## Event foundation

The initial compatibility baseline comes from components already suited to our AWS Kinesis event infrastructure. Each project follows its own source provenance, build, validation, and adoption process.

| Component | Selected source baseline | License | Attention Signals stage |
| --- | --- | --- | --- |
| Attention Signals Collector | [`2.10.0` source](https://github.com/snowplow/stream-collector/tree/2.10.0) | Apache 2.0 | [Public foundation established](https://github.com/AttentionSignals/collector) |
| Attention Signals Enrich | [`3.8.0` source](https://github.com/snowplow/enrich/tree/3.8.0) | Apache 2.0 | Baseline identified |
| Attention Signals S3 Loader | [`2.2.8` source](https://github.com/snowplow/snowplow-s3-loader/tree/2.2.8) | Apache 2.0 | Baseline identified |
| Attention Signals Elasticsearch Loader | [`0.10.2` source](https://github.com/snowplow/snowplow-elasticsearch-loader/tree/0.10.2) | Apache 2.0 | Baseline identified |
| Attention Signals Event Recovery | [`0.6.0` source](https://github.com/snowplow-incubator/snowplow-event-recovery/tree/0.6.0) | Apache 2.0 | Baseline identified |
| Attention Signals JavaScript Tracker | [`2.14.0`](https://github.com/snowplow/snowplow-javascript-tracker/tree/2.14.0) and [`3.22.1`](https://github.com/snowplow/snowplow-javascript-tracker/tree/3.22.1) | BSD 3-Clause | Baseline identified |
| Attention Signals Schema Library | [Iglu Central schemas](https://github.com/snowplow/iglu-central) | Apache 2.0 | Baseline identified |

An Iglu-compatible schema registry is also part of the architecture. Its implementation baseline is under review.

## What engineering ownership means

- **Provenance:** Preserve upstream history, copyright, license notices, and an auditable source baseline.
- **Compatibility:** Prove tracker, event, stream, storage, and downstream behavior before adoption.
- **Repeatable builds:** Establish Attention Signals-controlled artifacts and release processes.
- **Security ownership:** Review dependencies, generate software bills of materials, and scan container images.
- **Operational readiness:** Validate observability, scaling, failure behavior, and rollback.
- **Independent development:** Add capabilities through an Attention Signals-owned roadmap and release cycle.

Implementation code is taken only from compatible permissively licensed sources. Differently licensed upstream releases are not treated as source material for these forks.

## Roadmap

1. **Public foundation:** Publish the component inventory, source baselines, and project direction.
2. **Independent build:** Validate the unmodified Collector build and establish our release process.
3. **Compatibility validation:** Exercise the complete event path in staging.
4. **Progressive adoption:** Deploy Attention Signals-built artifacts with measured rollout and rollback.
5. **Independent evolution:** Deliver security maintenance and new platform capabilities, then sequence additional components by engineering need.

A component reaches **Production** only after an Attention Signals-built artifact is handling live production traffic. Repository creation alone does not establish that milestone.

## Current status

The seven component families above have identified compatibility baselines. Collector has the first dedicated Attention Signals source repository and public roadmap. Build validation is the next engineering milestone.

This repository currently provides platform architecture and project documentation. Component source code and releases live in their dedicated repositories as those projects are established.

## Open-source stewardship

Attention Signals is committed to clear attribution, license compliance, useful engineering documentation, and transparent project status. Our [branding and licensing policy](BRANDING.md) defines product naming, modification licensing, attribution, and compatibility rules for all seven component families.

The Attention Signals name and logo are project brand assets. Snowplow and related marks remain the property of their respective owners.

# Attention Signals Platform

**Open foundations. Independently engineered.**

Attention Signals is taking stewardship of the tag-based event collection and enrichment pipeline already proven in advertising operations. We are developing it as an independently maintained distribution with our own builds, security process, operational tooling, and original extensions.

This repository is the public map of that work: source baselines, engineering principles, compatibility targets, and the ownership roadmap.

## Current scope

**Attention Signals Collection & Enrichment** provides first-party event infrastructure for advertising and customer-data workloads.

The pipeline supplies reliable, well-described data to established downstream attribution, audience, analytics, and managed-media systems. The current initiative is focused on the collection and enrichment foundation beneath those capabilities.

## A foundation for independent businesses

Attention Signals is the shared technology layer on which independent products and businesses can build. Each application can have its own customers, roadmap, brand, and business model while using the same collection and enrichment infrastructure.

Our own Attention Signals products will use this foundation as it reaches production, creating a public **“Attention Signals on Attention Signals”** reference model. Partners and customers can then build separate applications and customer experiences on the same neutral technology layer.

The long-term objective is an ecosystem of independent businesses built on Attention Signals, demonstrated through real production reference implementations.

```text
Tags, SDKs, and event sources
              ↓
      Attention Signals Collector
              ↓
   Enrichment and event validation
              ↓
     Event streams and storage loaders
              ↓
 Existing measurement, audience, and analytics systems
```

Our improvement directions are:

- **Independent distribution:** Reproducible builds, controlled images, compatibility tests, security metadata, and versioned releases.
- **Operational ownership:** Deployment configuration, observability, scaling guidance, recovery procedures, and rollback.
- **First-party tag tooling:** Simplified installation, consent-aware collection, campaign identifiers, hashing workflows, and event debugging.
- **Advertising enrichment:** Campaign normalization, consent enforcement, geographic and user-agent normalization, invalid-traffic signals, and event provenance.
- **Data quality:** Schema reporting, bad-event diagnostics, freshness checks, reconciliation, and replay-safe recovery.
- **Cost and resilience:** Evidence-led throughput, backpressure, storage, latency, and infrastructure improvements.

## Event foundation

The initial compatibility baseline comes from components already used in our AWS Kinesis event infrastructure. Each project follows its own source provenance, build, validation, and adoption process.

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
- **Operational readiness:** Validate observability, scaling, failure behavior, recovery, and rollback.
- **Independent development:** Release original tag tooling, schemas, enrichment modules, and data-quality capabilities.

Implementation code is taken only from compatible permissively licensed sources. Differently licensed upstream releases are not treated as source material for these forks.

## Roadmap

1. **Source stewardship:** Publish verified component baselines, attribution, and project direction.
2. **Independent distribution:** Establish Attention Signals builds, tests, images, and security metadata.
3. **Compatibility validation:** Exercise the complete event path in staging against existing consumers.
4. **Production operation:** Deploy Attention Signals-built artifacts with measured rollout and rollback.
5. **Original extensions:** Develop tag tooling, advertising enrichment modules, and data-quality capabilities.
6. **Enterprise operations:** Add supported deployment options, customer-cloud capabilities, and operational service commitments.

The first differentiating release under consideration combines an Attention Signals tag distribution, initial advertising enrichment modules, and pipeline data-quality reporting. Its scope will be defined after the compatibility baseline.

A component reaches **Production** only after an Attention Signals-built artifact is handling live production traffic. Repository creation alone does not establish that milestone.

## Current status

The seven component families above have identified compatibility baselines. Collector has the first dedicated Attention Signals source repository and public roadmap. Build validation is the next engineering milestone.

This repository currently provides collection-and-enrichment architecture and project documentation. Component source code and releases live in their dedicated repositories as those projects are established.

## Open-source stewardship

Attention Signals is committed to clear attribution, license compliance, useful engineering documentation, and transparent project status. Our [branding and licensing policy](BRANDING.md) defines product naming, modification licensing, attribution, and compatibility rules for all seven component families.

The Attention Signals name and logo are project brand assets. Snowplow and related marks remain the property of their respective owners.

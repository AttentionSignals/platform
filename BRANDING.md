# Branding and licensing

Attention Signals independently develops and operates its platform while preserving the provenance and compatibility of its open-source foundations.

## Product naming

Use Attention Signals product names in public documentation, releases, container images, operational dashboards, and future user interfaces.

| Platform component | Attention Signals product name |
| --- | --- |
| Kinesis Collector | Attention Signals Collector |
| Kinesis Enrich | Attention Signals Enrich |
| S3 Loader | Attention Signals S3 Loader |
| Elasticsearch Loader | Attention Signals Elasticsearch Loader |
| Event Recovery | Attention Signals Event Recovery |
| JavaScript Trackers | Attention Signals JavaScript Tracker |
| Schema library | Attention Signals Schema Library |

Repository names use lowercase, hyphenated forms such as `collector`, `enrich`, `s3-loader`, `elasticsearch-loader`, `event-recovery`, `javascript-tracker`, and `schema-library`.

## Three kinds of references

### Product references: rebrand

Product titles, introductory copy, release names, Attention Signals container repositories, operational dashboards, and new user-facing interfaces use Attention Signals branding.

### Legal and historical references: preserve

Copyright statements, license texts, required notices, upstream source links, provenance records, and attribution must remain accurate. Replacing an upstream copyright holder or removing its license is not part of rebranding.

### Compatibility identifiers: preserve until deliberately migrated

Existing package names, configuration keys, event formats, tracker globals, schema URIs, and similar identifiers can be part of a working technical contract. They remain unchanged during parity-first development. Any later migration requires compatibility testing, documentation, and a deliberate release boundary.

## License policy

Each fork retains its upstream license. Attention Signals modifications within that fork use the same license, avoiding mixed-license source files and keeping redistribution terms clear.

| Component family | Upstream and modification license |
| --- | --- |
| Collector | Apache License 2.0 |
| Enrich | Apache License 2.0 |
| S3 Loader | Apache License 2.0 |
| Elasticsearch Loader | Apache License 2.0 |
| Event Recovery | Apache License 2.0 |
| Schema Library | Apache License 2.0 |
| JavaScript Tracker | BSD 3-Clause License |

Both licenses permit commercial use, modification, and distribution when their conditions are followed. They do not transfer upstream copyright or grant rights to upstream trademarks.

New standalone Attention Signals products can select a separate license when they do not incorporate upstream code. That decision belongs to each product and should not be used to relabel inherited source code.

## Component compatibility notes

- **Collector:** Preserve tracker endpoints, cookies, payload formats, Thrift output, configuration keys, and Kinesis behavior during compatibility releases.
- **Enrich:** Preserve event envelopes, enrichment behavior, failure formats, and schema resolution.
- **S3 Loader:** Preserve stream input, event serialization, storage layout, and downstream consumption.
- **Elasticsearch Loader:** Preserve event fields, index mappings, failure handling, and loader configuration until a versioned migration.
- **Event Recovery:** Preserve failed-event formats, recovery configuration, and recovered-event compatibility.
- **JavaScript Tracker:** Preserve the existing tracker global and network protocol. A future Attention Signals global can be introduced as an alias before any deprecations are considered.
- **Schema Library:** Preserve existing `iglu:com.snowplowanalytics...` schema identifiers. New Attention Signals-owned schemas should use the `com.attentionsignals` vendor namespace.

## Repository checklist

When a dedicated component repository is established:

1. Import only the selected, verified permissively licensed source baseline.
2. Preserve upstream Git history and copyright statements.
3. Keep the complete upstream license in a root `LICENSE` file.
4. Add an Attention Signals `NOTICE` identifying the product, upstream origin, and source release.
5. Record modifications in Git history and use prominent modification notices where required.
6. Apply Attention Signals branding to product-facing material without altering attribution.
7. Document retained compatibility identifiers and any intentional changes.
8. Review bundled third-party notices when dependencies or build tooling change.

The Attention Signals name and logo are project brand assets. An open-source license covering source code does not itself grant trademark rights.

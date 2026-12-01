<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Parse HL7 v2 Clinical Messages in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-hl7/actions/workflows/test.yml"><img src="https://github.com/Query-farm/vgi-hl7/actions/workflows/test.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-hl7/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-hl7?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/hl7/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-hl7</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that parses **HL7 v2.x** clinical messages —
the pipe-delimited format used across healthcare for ADT, ORU, ORM, and other
clinical events — into DuckDB rows you can query with SQL.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/hl7/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'hl7' AS hl7 (
  TYPE vgi,
  LOCATION 'oci://ghcr.io/query-farm/vgi-hl7:0.5.0'
);

-- Turn a table of raw messages into an ordered message log: skip malformed
-- rows with is_valid_hl7, read the send time (MSH-7) with hl7_get as a
-- TIMESTAMP, and add the control id, message type, and version from the MSH
-- accessors (here: MSG00001 ADT^A01 at 12:00, then MSG00002 ORU^R01 at
-- 12:30).
SELECT strptime(
  hl7.main.hl7_get(message, 'MSH-7'),
  '%Y%m%d%H%M%S'
) AS sent_at,
  hl7.main.hl7_message_control_id(message) AS control_id,
  hl7.main.hl7_message_type(message) AS message_type,
  hl7.main.hl7_version(message) AS version
FROM hl7.main.example_messages
WHERE hl7.main.is_valid_hl7(message)
ORDER BY sent_at, control_id;

-- List the built-in sample messages, richest first, showing their type,
-- trigger event, and segment count.
SELECT name, message_type, trigger_event, segment_count
FROM hl7.main.example_messages
ORDER BY segment_count DESC, name;

-- Malformed text validates as false (never errors).
SELECT hl7.main.is_valid_hl7('not an hl7 message');
```

## Documentation

- **[Orchard: Parse HL7 v2 Clinical Messages](https://query.farm/products/orchard/connectors/hl7/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/hl7/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make build      # fat JAR -> build/libs/vgi-hl7-<ver>-all.jar
make test-unit  # JUnit: parser + table functions + scalars
make test-sql   # fat JAR + fixtures + haybarn-unittest E2E over test/sql/*
make test       # both
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm

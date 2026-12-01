<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query X12 EDI and UN/EDIFACT Interchanges in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-x12/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-x12/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-x12/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-x12?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/x12/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-x12</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

**Query raw ANSI ASC X12 EDI and UN/EDIFACT interchanges directly from DuckDB
SQL.** `vgi-x12` is a [VGI](https://query.farm) worker that DuckDB `ATTACH`es
over Apache Arrow IPC. It sniffs each interchange's own delimiters out of the
fixed-width ISA, explodes the ISA/GS/ST envelope into segment / element rows,
validates the structural segment counts and control numbers, detects the
transaction type, and — for the common healthcare / B2B transaction sets — emits
shaped, named-segment relational views.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/x12/">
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

ATTACH 'x12' AS x12 (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-x12'
);

-- Classify sample EDI files (committed in this repo, pinned to a release
-- tag) by transaction set type for routing.
SELECT filename, x12.main.transaction_type(content) AS tx_type
FROM read_text(
  ['https://raw.githubusercontent.com/Query-farm/vgi-x12/v0.5.0/data/claim_837.837',
  'https://raw.githubusercontent.com/Query-farm/vgi-x12/v0.5.0/data/era_835.835',
  'https://raw.githubusercontent.com/Query-farm/vgi-x12/v0.5.0/data/po_850.850',
  'https://raw.githubusercontent.com/Query-farm/vgi-x12/v0.5.0/data/orders_edifact.edi']
)
ORDER BY filename;

-- List the shaped X12 transaction sets and their read_* function.
SELECT transaction_set, shaped_function
FROM x12.main.transaction_sets
WHERE family = 'X12'
ORDER BY transaction_set;

-- Find which shaped function parses 835 remittance advice.
SELECT shaped_function, summary
FROM x12.main.transaction_sets
WHERE transaction_set = '835';
```

## Documentation

- **[Orchard: Query X12 EDI and UN/EDIFACT Interchanges](https://query.farm/products/orchard/connectors/x12/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/x12/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm

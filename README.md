# GitHub Bot & Automated Issues Dataset (500K+ Issues, ZSTD Parquet)

> Over 500,000 real-world GitHub issues across open-source automation, robotics, and agent frameworks — converted from 2.8 GB CSV into compact ZSTD Parquet with English-standardized columns.

[![Rows](https://img.shields.io/badge/rows-10,457,480-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`10,457,480` total rows, `536.3 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/github-robot-issues-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `github_robot_issues_full.parquet` | 10,457,480 | 536.27 MB | [Download Parquet](https://github.com/everyinfra/github-robot-issues-dataset/releases/down |

## Top 15 Repositories by Issue Count

| Repository | Issues | Earliest | Latest |
| --- | --- | --- | --- |
|  - **Abstract** | 88,590 | None | None |
| ``` | 88,489 | None | None |
| --- | 52,939 | None | None |
| </details> | 28,772 | None | None |
| " | 26,666 | GitHub sha | https://gi |
|   <hr> | 26,635 | None | None |
|     } | 21,764 | None | None |
| [f=-000001] SetSettings Int | 19,136 | None | None |
| [f=-000001] SetSettings Value | 18,234 | None | None |
| <details> | 17,280 | None | None |
|  - **Subjects:** Computer Vision and Pattern Recognition (cs.CV) | 17,153 | None | None |
|    | 16,924 | None | None |
| } | 15,872 |  'configur |  'configur |
| <TR align=center> | 14,477 | None | None |
| 	server=1000000000000000000000000000000000000000000000000000000000000000000000000000000000 | 11,736 | None | None |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/github-robot-issues-dataset/releases/download/v2026.12/github_robot_issues_full.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("github_robot_issues_full.parquet")
```

## Schema Preview (`github_robot_issues_full.parquet`)

| Column | Parquet Type |
| --- | --- |
| `repo` | `VARCHAR` |
| `issue_number` | `VARCHAR` |
| `title` | `VARCHAR` |
| `body` | `VARCHAR` |
| `state` | `VARCHAR` |
| `comments_count` | `VARCHAR` |
| `created_at` | `VARCHAR` |
| `author` | `VARCHAR` |
| `source` | `VARCHAR` |
| `url` | `VARCHAR` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-ghbot-b&utm_source=github&utm_medium=dataset&utm_campaign=github-robot-issues-dataset) — Query live GitHub repos, developer discussions, and 121 platforms via EveryInfra API & MCP.

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/github-robot-issues and public GitHub issue records) and enriched with reproducible refresh tooling._

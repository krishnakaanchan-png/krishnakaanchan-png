# Kaanchan Krishna

**Senior Data & AI Engineer · Apache Iceberg contributor · [LinkedIn](https://www.linkedin.com/in/kaanchankrishna/)**

I’ve spent about 12 years building data platforms and pipelines. I work mostly in Python, SQL and Spark, with Databricks, Snowflake, Airflow and dbt.

I like tracking down failures that are easy to miss. A table disappears during SQL translation. A test suite covers every line and still misses 37 bugs. Here’s what I found.

## Open source

### Apache Iceberg · Three merged fixes in PyIceberg

I [reported a bug](https://github.com/apache/iceberg-python/issues/3885) where reading from a second Azure Data Lake Storage account could reuse the first account’s filesystem. My [fsspec fix](https://github.com/apache/iceberg-python/pull/3886) makes PyIceberg resolve the account for each location.

In the PyArrow backend, I [kept the account name out of the file path](https://github.com/apache/iceberg-python/pull/3884) and [added a fallback](https://github.com/apache/iceberg-python/pull/3936) that reads it from the URI when the configuration leaves it out.

### SQLGlot · A missing table

I [reported and reproduced](https://github.com/tobymao/sqlglot/issues/8297) a case where an unnamed table-level `UNIQUE` constraint caused SQLGlot to drop the entire `CREATE TABLE` statement for Spark, Databricks, Hive and Materialize. The project [merged a fix](https://github.com/tobymao/sqlglot/pull/8300) that preserves the table.

## AI and developer tools

**[killcount](https://github.com/krishnakaanchan-png/killcount)** · I built a test-writing agent that learns from the bugs its tests miss. Across 12 Python modules, it caught **629 of 666 injected faults**, up from 605 with a single prompt. Even at 100% line coverage, 37 faults slipped through.

**[WonderLab](https://github.com/krishnakaanchan-png/wonderlab)** · Turn a diagram or a written prompt into an animated explanation. You can scrub through the sequence, inspect individual parts and ask questions. I also built an MCP prototype so agents can generate lessons asynchronously.

## More projects

| Project | What it does |
| --- | --- |
| [Candidate ranker](https://github.com/krishnakaanchan-png/ai_candidate_ranker) | Scores 100,000 profiles in about 8 seconds on CPU using a rules-based ranking pipeline. |
| [Gaze Mouse KVM](https://github.com/krishnakaanchan-png/gaze-mouse-kvm) | Moves the cursor between two computers by tracking where you look with a webcam. |
| [BabelsGlyph](https://github.com/krishnakaanchan-png/BabelsGlyph) | Runs a Python side-scroller in the browser through WebAssembly. |

### Selected private work

- **Data pipelines** — I built a daily market data pipeline with historical backfills and walk-forward backtesting.
- **Evaluation** — I designed analytical tasks with scoring criteria that check one fact at a time. I also built a maths tutor that identifies the repeated step behind a child’s arithmetic mistakes.
- **Apps and automation** — I built a mobile journal with on-device storage, fixed recurring dependency checks in CI and connected Mac screenshots to the Android clipboard.

# Kaanchan Krishna

**Senior Data & AI Engineer · Apache Iceberg contributor · [LinkedIn](https://www.linkedin.com/in/kaanchankrishna/)**

I’ve spent about 12 years building data platforms and pipelines. I work mostly in Python, SQL and Spark, with Databricks, Snowflake, Airflow and dbt.

I’m drawn to bugs that hide behind a successful run. What happens when the next table lives in a different storage account? How many bugs can a test suite miss with 100% line coverage?

## Apache Iceberg · Azure storage

I contributed **three merged fixes** to [PyIceberg](https://github.com/apache/iceberg-python), the Python implementation of Apache Iceberg.

- **Switching accounts** — I fixed a bug where the first Azure Data Lake Storage account could carry over to later reads. The fsspec backend now resolves the account for each location. [#3886](https://github.com/apache/iceberg-python/pull/3886)
- **Reading Azure paths** — I fixed how PyArrow separates the account from the file path and added a fallback that reads the account from the URI when configuration omits it. [#3884](https://github.com/apache/iceberg-python/pull/3884) · [#3936](https://github.com/apache/iceberg-python/pull/3936)

## [killcount](https://github.com/krishnakaanchan-png/killcount) · Do AI-generated tests catch bugs?

I built an agent that injects faults into code, runs its tests and uses the faults that slip through to write better tests.

Across 12 Python modules, the agent caught **629 of 666 injected faults**. A single prompt caught 605. Even with 100% line coverage, the agent missed 37.

## Other things I’ve built

| Project | What it does |
| --- | --- |
| [Candidate ranker](https://github.com/krishnakaanchan-png/ai_candidate_ranker) | Scores 100,000 profiles in about 8 seconds on CPU using a rules-based ranking pipeline. |
| [Gaze Mouse KVM](https://github.com/krishnakaanchan-png/gaze-mouse-kvm) | Moves the cursor between two computers by tracking where you look with a webcam. |
| [BabelsGlyph](https://github.com/krishnakaanchan-png/BabelsGlyph) | Runs a Python side-scroller in the browser through WebAssembly. |

In private projects, I’ve built a daily market data pipeline with historical backfills and walk-forward backtesting, and a mobile app that keeps journal entries on the device. I also built a tool to send screenshots from my Mac straight to my Android clipboard.

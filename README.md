# Kaanchan Krishna

**Senior AI & Data Engineer · Apache Iceberg contributor · [LinkedIn](https://www.linkedin.com/in/kaanchankrishna/)**

I build AI agents and design experiments to find out when they work. My projects include an agent that writes tests, a tutor that diagnoses arithmetic mistakes and a tool that turns diagrams into interactive lessons. I bring about 12 years of experience building data platforms and pipelines to that work.

## AI agents and evaluation

### [killcount](https://github.com/krishnakaanchan-png/killcount) · Can an agent tell when its tests are weak?

I gave a coding agent a tool that introduces one small fault at a time. Its tests have to pass on the original code first. When a fault slips through, the agent sees the exact code change and writes a test for the behavior it missed.

I compared three approaches on the same **666 injected faults across 12 Python modules**.

| Test generation method | Faults caught |
| --- | ---: |
| Single prompt | 605 |
| Six attempts without fault feedback | 611 |
| Six attempts with fault feedback | **629** |

Feedback helped the agent catch **18 more faults** than retries alone. Even with 100% line coverage, it missed 37.

### Adaptive AI tutor · Finding the reasoning behind a wrong answer

Why might a learner get `72 − 38 = 46`? They may be subtracting the smaller digit from the larger one in each column. I modeled 14 common mistakes as functions and used Bayesian inference to choose the next question that best distinguishes the likely explanations.

The tutor makes the same mistake and asks the learner to teach it the correct method. A language model assesses the explanation. Separate checks verify the numbers and vocabulary in generated word problems.

In a **simulation** with a 10% chance of a slip per answer, the system identified the underlying procedure **96.9% of the time**, averaging four questions.

### [WonderLab](https://github.com/krishnakaanchan-png/wonderlab) · Interactive lessons from images and text

I built a tool that turns a diagram or written prompt into an animated walkthrough. Learners can pause, inspect a component and ask the model to jump to the step that explains it. I also built a Model Context Protocol (MCP) prototype so agents can generate lessons asynchronously and open them in the same viewer.

### Benchmarks for analytical reasoning

I design tasks that ask models to make decisions from real datasets. I split complex scoring criteria into individual checks so reviewers can see which facts a model got right and where its reasoning broke down.

## Open source

### Apache Iceberg · Three merged fixes in PyIceberg

I [reported a bug](https://github.com/apache/iceberg-python/issues/3885) where reading from a second Azure Data Lake Storage account could reuse the first account’s filesystem. My [fsspec fix](https://github.com/apache/iceberg-python/pull/3886) makes PyIceberg resolve the account for each location.

In the PyArrow backend, I [kept the account name out of the file path](https://github.com/apache/iceberg-python/pull/3884) and [added a fallback](https://github.com/apache/iceberg-python/pull/3936) that reads it from the URI when the configuration leaves it out.

### SQLGlot · A missing table

I [reported and reproduced](https://github.com/tobymao/sqlglot/issues/8297) a case where an unnamed table-level `UNIQUE` constraint caused SQLGlot to drop the entire `CREATE TABLE` statement for Spark, Databricks, Hive and Materialize. The project [merged a fix](https://github.com/tobymao/sqlglot/pull/8300) that preserves the table.

## More projects

| Project | What it does |
| --- | --- |
| [Candidate ranker](https://github.com/krishnakaanchan-png/ai_candidate_ranker) | Scores 100,000 profiles in about 8 seconds on CPU using a rules-based ranking pipeline. |
| [Gaze Mouse KVM](https://github.com/krishnakaanchan-png/gaze-mouse-kvm) | Moves the cursor between two computers by tracking where you look with a webcam. |
| [BabelsGlyph](https://github.com/krishnakaanchan-png/BabelsGlyph) | Runs a Python side-scroller in the browser through WebAssembly. |

I also work with **Python, SQL, Spark, Databricks, Snowflake, Airflow and dbt**. My private projects include a market data pipeline with historical backfills and walk-forward backtesting, a mobile journal with on-device storage and a tool that sends Mac screenshots to the Android clipboard.

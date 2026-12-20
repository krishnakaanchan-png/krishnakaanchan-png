# Kaanchan Krishna

**Senior AI Engineer · Apache Iceberg contributor · [LinkedIn](https://www.linkedin.com/in/kaanchankrishna/)**

I build and evaluate AI agents for software engineering and data analysis. My focus is reliability — how to tell when an agent has made a sound decision, where it went wrong, and whether a change actually improved it. I bring about 12 years of experience building data platforms and pipelines to that work.

## LLM evaluation and agent reliability

**Analytical reasoning.** I design benchmarks that require agents to reconcile conflicting records across logs, spreadsheets and structured datasets before making a recommendation. I write reference solutions that compute the expected result from the same inputs. Automated tests check the numbers and output files, while an LLM judge scores the evidence behind each conclusion against a weighted rubric.

**Coding agents.** I use mutation testing to measure whether AI-generated tests catch defects. In a [controlled benchmark](https://github.com/krishnakaanchan-png/killcount) across 12 Python modules, I held the submission budget at six attempts per module. Showing the agent which code changes escaped detection raised the number of faults caught from **611 to 629 out of 666**. Even with full line coverage, 37 faults went undetected.

## Open-source contributions

**Apache Iceberg · Three merged PyIceberg fixes**

- I [reported](https://github.com/apache/iceberg-python/issues/3885) and [fixed](https://github.com/apache/iceberg-python/pull/3886) a bug that could route reads for a second Azure Data Lake Storage account through the first account’s filesystem. The fsspec backend now resolves the account for each location.
- In the PyArrow backend, I [separated the storage account from the file path](https://github.com/apache/iceberg-python/pull/3884) and [added account discovery from the URI](https://github.com/apache/iceberg-python/pull/3936) when configuration omits it.

**SQLGlot · SQL translation across four dialects**

I [reproduced and reported](https://github.com/tobymao/sqlglot/issues/8297) a case where an unnamed `UNIQUE` constraint caused the entire `CREATE TABLE` statement to disappear when targeting Spark, Databricks, Hive or Materialize. The [upstream fix](https://github.com/tobymao/sqlglot/pull/8300) preserves the table.

## Production engineering

I’ve built batch pipelines with historical backfills, deployed Python services on Azure and automated release checks in GitHub Actions. My CI workflows run integration tests against PostgreSQL, scan dependencies and container images, and verify that the final image can execute a real workload before release.

**Data stack** · Python, SQL, Spark, Databricks, Snowflake, Airflow and dbt

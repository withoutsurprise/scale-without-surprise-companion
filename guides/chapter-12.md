# Chapter 12 · Testing space, maintenance, and recovery

Use the [data capacity example](../examples/data_capacity_math.py) to reproduce the constructed storage, transfer, replay, and WAL calculations. Replace the inputs with measurements from your operating environment.

## Price retention and retrieval

These rates describe the Google Cloud Iowa region as checked October 4, 2026. Price queries, retrieval, and preparation separately for each use of the archive.[^ch12_gcp_prices]

| One pebibyte in Iowa | Monthly cost |
|---|---:|
| Cloud Storage Standard | 1,048,576 × $0.02 ≈ **$21,000** |
| Spanner storage | 1,048,576 × $0.30 ≈ **$315,000** |
| Spanner compute at the storage minimum | 103 nodes × $0.90 × 730 hours ≈ **$68,000** |

## Cassandra · Test the busiest replica

Test representative partition sizes and skew, replication, consistency, foreground traffic, and current repair and compaction. A single customer partition stays together on the nodes that hold its replicas. Repair needs enough time and bandwidth to finish within the tombstone grace period.[^ch12_cass_model][^ch12_cass_compact][^ch12_cass_repair]

| Constructed case | Calculation |
|---|---|
| Current data | 24 TiB × 3 copies = 72 TiB excluding indexes, logs, snapshots, and temporary work |
| Two months of growth | 72 TiB + 2 TiB × 2 months × 3 copies = 84 TiB, 14 per node across six nodes |
| Seventh node | 84 ÷ 7 = 12 TiB per node on average |
| Transfer time | 12 × 1,048,576 MiB ÷ 200 MiB/s ÷ 3,600 = 17.5 hours |
| Rate required for a four-hour transfer | 12 × 1,048,576 ÷ (4 × 3,600) ≈ 874 MiB/s |

Add preparation, interruption, validation, and cleanup time. Keep the space assigned to transferred data on the old nodes until `nodetool cleanup` finishes. Compare live and total SSTable disk use, pending compactions, and local latency. Capture elapsed time on busy replicas, and check whether repair can finish before the next deadline. Use a representative custom NoSQLBench profile. The Cassandra project deprecates `cassandra-stress`.[^ch12_cass_move][^ch12_cass_metrics][^ch12_cass_stress]

## Kafka · Size retention and replay separately

For the delete policy, check retention time and bytes per partition. Size limits can expire records first and cleanup works on whole log segments. Verify whether the application relies on full event history or the latest value by key.[^ch12_kafka_retention][^ch12_kafka_design]

For a delete-policy example without tiered storage, assume an aggregate append rate of 10 MiB/s measured in its stored representation, seven days of retention, and three replicas. The simplified retained-log estimate is:

$$
10\text{ MiB/s}\times(7\times86{,}400\text{ s})\times3
=18{,}144{,}000\text{ MiB}\approx17.3\text{ TiB}.
$$

At twice the retention period, the same workload takes 34.6 TiB for the log. Allow separately for cleanup delay, indexes, operational logs, movement, and reserve.

In a replay test with 2 TiB outstanding, 60 MiB/s processing capacity, and 20 MiB/s live arrivals, the backlog shrinks at 40 MiB/s. It takes 2 × 1,048,576 ÷ (40 × 3,600) = 14.6 hours to catch up. Check retained age at each point in the replay. Time end to end through the destination while live writes continue.

Try the actual key and record size distributions, acknowledgments, and placement. Kafka’s metrics include under-replicated partitions and request-handler idle time, plus consumer `records-lag-max`. OpenMessaging Benchmark can recreate a consumer backlog and vary the production rate and partition count. Cruise Control exposes resource and placement constraints. Check transfer volume and bandwidth for a proposed rebalance.[^ch12_kafka_metrics][^ch12_kafka_bench][^ch12_cruise]

Check one reader per partition before adding more traditional group consumers. Share groups, production-ready in Kafka 4.2, can share a partition with out-of-order delivery. For Azure Event Hubs, confirm the selected tier’s features, retention limits, and replay rates instead of estimating broker disk from replication. Standard’s seven-day maximum cannot satisfy a fourteen-day request.[^ch12_kafka_groups][^ch12_eventhubs]

## PostgreSQL · Separate the expensive query from deferred work

Where `pg_stat_statements` is already configured, it exposes execution counts, aggregate execution time, block activity, and WAL generation grouped by statement identity.[^ch12_pg_statements] This read-only starting query is written for PostgreSQL 18 (`stats_since` needs 17 or later), assumes the extension is already loaded, and needs `pg_read_all_stats` or equivalent rights to show other users' statements. It does not install or configure anything.

```sql
SELECT dbid, userid, queryid, toplevel, calls,
       total_exec_time, mean_exec_time,
       rows, wal_bytes, stats_since,
       left(query, 60) AS query_start
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

Compare counts and total time over the reported interval. Check for double-counting if nested statements are tracked. Test small and large customer histories in a controlled environment using `EXPLAIN (ANALYZE, BUFFERS)`, which executes the statement. In PostgreSQL 18 buffers are already included by default. Use rate-controlled `pgbench` with representative transactions. Check the additional scans and ongoing write cost of a concurrently built index. Azure Query Store is opt-in and retains seven days by default, with separate wait sampling and limitations on the Burstable tier.[^ch12_pg_statements][^ch12_pg_explain][^ch12_pgbench][^ch12_pg_locks][^ch12_azure_query]

Measure how fast ordinary vacuum makes space reusable and whether freezing is keeping pace. Budget a full rewrite and exclusive lock for `VACUUM FULL`. Azure PostgreSQL flexible server requires a new server and restore to shrink storage. Check recovery and retention obligations before expecting a saving from deleting detached EBS storage.[^ch12_pg_vacuum][^ch12_azure_storage][^ch12_ebs]

For a stalled replication slot, multiply measured WAL generation rate by elapsed time. At 40 MiB/s for six hours, the added retention is 40 × 6 × 3,600 = 864,000 MiB, about 844 GiB. Add prior retained WAL before checking space. Test the consumer rebuild route if imposing a slot keep-size limit or idle timeout could remove the record of changes that it needs.[^ch12_pg_slots]

## Time the recovery and client handoff

For Azure PostgreSQL flexible server, point-in-time restore within the configured 7–35 day window creates a new server. Budget the overlap, redirect clients, re-create applicable server parameters and access rules, and configure high availability on the restored server. For Amazon RDS certificate authority changes, verify the trust stores of direct clients and test fresh connections, including infrequent jobs.[^ch12_azure_restore][^ch12_rds_ca]

## Record the decision

| Record | What the decision needs |
|---|---|
| Business obligation | Customer, useful outcome, retention purpose, latency requirement, recovery deadline, and who may change each commitment |
| Data footprint | Logical versus physical measurements, indexes and logs included, replica scope, growth and deletion assumptions, and placement distribution |
| Work and limits | Foreground demand, tested bottleneck, maintenance backlog and its deadline, effective transfer or replay rate, and competing work |
| Operating scenarios | Normal service, maintenance, expansion, a specified failure, recovery, and migration overlap; identify which coincide |
| Evidence boundary | Engine version, configuration, schema/query assumptions, measurement window, test conditions, and unresolved questions |
| Decision | Action, cost, resource location, lead time, accountable owner, review trigger, and the consequence if the assumption is wrong |

[^ch12_gcp_prices]: Google Cloud, [“Cloud Storage pricing”](https://cloud.google.com/storage/pricing) and [“Spanner pricing”](https://cloud.google.com/spanner/pricing), checked October 4, 2026, us-central1 (Iowa) list prices: Cloud Storage Standard $0.02, Nearline $0.01, Coldline $0.004 and Archive $0.0012 per GiB-month; Spanner regional SSD storage $0.30 per GiB-month including replication, and Standard-edition compute $0.90 per node-hour. Google Cloud, [“Quotas and limits”](https://cloud.google.com/spanner/quotas) for Spanner, last updated October 2, 2026, for 10 TiB of storage per node. List prices before discounts and free tiers, excluding operations, network, retrieval and backup charges; other regions and editions differ. The arithmetic is the author's.

[^ch12_cass_model]: Apache Cassandra documentation, [“RDBMS design”](https://cassandra.apache.org/doc/latest/cassandra/developing/data-modeling/data-modeling_rdbms.html) and [“Data Definition”](https://cassandra.apache.org/doc/latest/cassandra/developing/cql/ddl.html), checked October 3, 2026. Query-first modeling and partitions as undivided units of storage; the customer example is hypothetical.

[^ch12_cass_compact]: Apache Cassandra 5.0 documentation, [“Compaction overview”](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/compaction/overview.html), checked October 3, 2026. SSTables, tombstones, the 864,000-second default `gc_grace_seconds`, and when compaction may drop a tombstone.

[^ch12_cass_repair]: Apache Cassandra 5.0 documentation, [“Repair”](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/repair.html), checked October 3, 2026. Resource cost, the reappearance risk, and the seven-day suggestion; follow the deployed version's guidance.

[^ch12_cass_move]: Apache Cassandra documentation, [“Adding, replacing, moving and removing nodes”](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/topo_changes.html), checked October 3, 2026. Range streaming, consistent-bootstrap failure when a replica is unavailable, and moved data counting against the old nodes until cleanup, a compaction type in “Compaction overview.” The node count, sizes and rates here are invented.

[^ch12_cass_metrics]: Apache Cassandra documentation, [“Monitoring”](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/metrics.html), checked October 3, 2026. Live versus total SSTable disk use, pending compactions and latency; use the deployed version's definitions.

[^ch12_cass_stress]: Apache Cassandra documentation, [“Cassandra Stress”](https://cassandra.apache.org/doc/latest/cassandra/tooling/cassandra-stress.html), checked October 3, 2026: deprecated in favor of [NoSQLBench](https://github.com/nosqlbench/nosqlbench), with user-mode profiles for custom schemas. No benchmark was run.

[^ch12_kafka_retention]: Apache Kafka 4.3 documentation, [“Topic Configs”](https://kafka.apache.org/43/configuration/topic-configs/), checked October 3, 2026. The quoted `retention.ms` description, per-partition `retention.bytes`, and segment-based deletion; tiered storage is not modeled, and the figures are not sizing recommendations.

[^ch12_kafka_design]: Apache Kafka 4.3 documentation, [“Design”](https://kafka.apache.org/43/design/design/), checked October 3, 2026; the downloads page still listed 4.3.1 (June 25, 2026) as the newest release when rechecked October 4, 2026. Replay of retained records; consumption versus deletion and key compaction.

[^ch12_kafka_metrics]: Apache Kafka 4.3 documentation, [“Monitoring”](https://kafka.apache.org/43/operations/monitoring/), checked October 3, 2026. `UnderReplicatedPartitions`, `RequestHandlerAvgIdlePercent`, and the consumer-published `records-lag-max`.

[^ch12_kafka_bench]: OpenMessaging, [“The OpenMessaging Benchmark Framework”](https://openmessaging.cloud/docs/benchmarks/), checked October 3, 2026. Workload parameters, including consumer backlog size; validate the release and driver. No comparative performance claim is made.

[^ch12_cruise]: [Cruise Control for Apache Kafka](https://github.com/cruise-control-for-kafka/cruise-control), checked October 3, 2026. Resource modeling and rebalance goals; not connected to a cluster for this chapter.

[^ch12_kafka_groups]: Apache Kafka 4.3 documentation, [“Design”](https://kafka.apache.org/43/design/design/); [“Apache Kafka 4.2.0 Release Announcement”](https://kafka.apache.org/blog/2026/02/17/apache-kafka-4.2.0-release-announcement/), February 17, 2026 (share groups production-ready); [KIP-932, “Queues for Kafka”](https://cwiki.apache.org/confluence/display/KAFKA/KIP-932%3A+Queues+for+Kafka), “Ordering”; all checked October 3, 2026.

[^ch12_eventhubs]: Microsoft, [“What is Azure Event Hubs for Apache Kafka?”](https://learn.microsoft.com/en-us/azure/event-hubs/azure-event-hubs-apache-kafka-overview) and [“Compare Azure Event Hubs tiers”](https://learn.microsoft.com/en-us/azure/event-hubs/compare-tiers), checked October 3, 2026. Kafka support by tier, retention limits and per-tier throughput limits.

[^ch12_pg_statements]: PostgreSQL 18 documentation, [“pg_stat_statements”](https://www.postgresql.org/docs/18/pgstatstatements.html), checked October 3, 2026. Setup, visibility, `toplevel`, timing and WAL fields; `stats_since` arrived in 17. The query, minus that column, ran on a disposable PostgreSQL 14 instance, not on 18 or production.

[^ch12_pg_explain]: PostgreSQL 18 documentation, [“Using EXPLAIN”](https://www.postgresql.org/docs/18/using-explain.html), checked October 3, 2026. Arbitrary cost units, `ANALYZE` executing the statement, and `ANALYZE` implicitly enabling `BUFFERS`.

[^ch12_pgbench]: PostgreSQL 18 documentation, [“pgbench”](https://www.postgresql.org/docs/18/pgbench.html), checked October 3, 2026. Custom scripts, target-rate scheduling, latency and skipped transactions.

[^ch12_pg_locks]: PostgreSQL 18 documentation, [“CREATE INDEX”](https://www.postgresql.org/docs/18/sql-createindex.html) and [“Explicit Locking”](https://www.postgresql.org/docs/18/explicit-locking.html), checked October 3, 2026. Write blocking, many-hour builds on very large tables, and the concurrent build's extra scan, waits and load; the capacity interpretation is the author's.

[^ch12_azure_query]: Microsoft, [“Query Store in Azure Database for PostgreSQL flexible server”](https://learn.microsoft.com/en-us/azure/postgresql/monitor/concepts-query-store), checked October 3, 2026. Opt-in capture, separate wait sampling, seven-day default retention and the Burstable-tier warning; no live measurement is claimed.

[^ch12_pg_vacuum]: PostgreSQL 18 documentation, [“Routine Vacuuming”](https://www.postgresql.org/docs/18/routine-vacuuming.html), checked October 3, 2026. Reuse versus release, the steady-state goal, `VACUUM FULL`'s copy and `ACCESS EXCLUSIVE` lock, and read-only operation near wraparound.

[^ch12_azure_storage]: Microsoft, [“Limits in Azure Database for PostgreSQL flexible server”](https://learn.microsoft.com/en-us/azure/postgresql/configure-maintain/concepts-limits), checked October 3, 2026. Storage cannot be reduced without a dump and restore to a new server.

[^ch12_ebs]: AWS Prescriptive Guidance, [“Delete unattached Amazon EBS volumes”](https://docs.aws.amazon.com/prescriptive-guidance/latest/optimize-costs-microsoft-workloads/ebs-delete-ebs-volumes.html), checked November 28, 2026. Provisioned storage charges continue for detached volumes. AWS advises checking dependencies, backups and retention requirements before deleting.

[^ch12_pg_slots]: PostgreSQL 18 documentation, [“Log-Shipping Standby Servers”](https://www.postgresql.org/docs/18/warm-standby.html), [“Replication”](https://www.postgresql.org/docs/18/runtime-config-replication.html) and [“Logical Decoding Concepts”](https://www.postgresql.org/docs/18/logicaldecoding-explanation.html), checked October 3, 2026. Slots filling `pg_wal`, `max_slot_wal_keep_size` (unlimited by default), `idle_replication_slot_timeout` (new in 18, off by default), and slots retaining WAL and catalog rows.

[^ch12_azure_restore]: Microsoft, [“Backup and restore in Azure Database for PostgreSQL flexible server”](https://learn.microsoft.com/en-us/azure/postgresql/backup-restore/concepts-backup-restore) and [“Limits in Azure Database for PostgreSQL flexible server”](https://learn.microsoft.com/en-us/azure/postgresql/configure-maintain/concepts-limits), checked October 3, 2026. 7–35-day retention, restore to a new server of the same size, and settings to re-create; recovery time needs an application-specific test.

[^ch12_rds_ca]: Amazon RDS User Guide, [“Rotating your SSL/TLS certificate”](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL-certificate-rotation.html), checked November 28, 2026. Client trust-store updates precede the database CA change. Server certificate rotation depends on engine support. RDS Proxy uses a different certificate arrangement.

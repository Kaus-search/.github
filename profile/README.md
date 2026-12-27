<p align="center">
  <img src="https://raw.githubusercontent.com/wagondb/.github/main/profile/wagon-mark.png" width="96" alt="Wagon logo">
</p>

<h1 align="center">Wagon</h1>

<p align="center">
  A search engine in Rust for ranked feeds, where the numbers change more often than the documents.
</p>

<p align="center">
  <a href="https://kaus.chithraguptha.com">Website</a> ·
  <a href="https://github.com/wagondb/wagondb#install">Install</a> ·
  <a href="https://github.com/wagondb/wagondb/blob/main/FEATURES.md">Features</a> ·
  <a href="https://github.com/wagondb/wagondb/blob/main/docs/migration.md">Migrating from OpenSearch</a>
</p>

---

Wagon is built on [Tantivy](https://github.com/quickwit-oss/tantivy) and speaks an Elasticsearch-compatible HTTP API, so most existing queries and clients carry over. It runs as one binary, with no JVM to tune.

### What makes it different

- **Live counters.** Bump a like or view count in place and the ranking changes. Nothing is reindexed.
- **Ranking as an expression.** Combine text relevance, fast fields, counters and request parameters in a compiled expression instead of a scripting plugin.
- **Exact aggregations across shards.** Shard results are merged before truncation, so there is no error bound to tune.
- **Built to operate.** Write-ahead log with crash recovery, sharding and replicas, snapshots, authentication and TLS, and a Kubernetes operator with a Helm chart.

### Try it in 30 seconds

```bash
git clone https://github.com/wagondb/wagondb && cd wagondb
docker compose up   # wagond on :8080, demo corpus and dashboard included
```

### Repositories

| Repository | What it is |
|---|---|
| [wagondb](https://github.com/wagondb/wagondb) | The search engine server, the `wagonctl` CLI, the Kubernetes operator and the Helm chart (Rust, Apache-2.0) |
| [wagon-clients](https://github.com/wagondb/wagon-clients) | Official clients for TypeScript, Python, Ruby, Go, Rust and Java |
| [search-engines-book](https://github.com/wagondb/search-engines-book) | An interactive search engine built from first principles, for learning how each piece works |

### Status

Young, and honest about it: version 1.x, one author, no production users yet. Read [Is Wagon for you?](https://github.com/wagondb/wagondb#is-wagon-for-you) before adopting it.

Bug reports and questions are welcome in [issues](https://github.com/wagondb/wagondb/issues).

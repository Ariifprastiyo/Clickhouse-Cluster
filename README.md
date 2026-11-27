# ClickHouse Cluster with ClickHouse Keeper

![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black)
![Linux](https://img.shields.io/badge/Linux-bare%20metal%20%2F%20VM-FCC624?style=flat-square&logo=linux&logoColor=black)

Configuration for a self-managed ClickHouse cluster on VMs: one shard with two replicas, coordinated by a three-node ClickHouse Keeper ensemble (no ZooKeeper).

## Topology

```
                 ┌──────────────────── cluster "default" ────────────────────┐
                 │  shard 1                                                  │
                 │   ├─ replica: clickhouse1.example.local:9000              │
                 │   └─ replica: clickhouse2.example.local:9000              │
                 └───────────────────────────────────────────────────────────┘
  ClickHouse Keeper (Raft, port 9234; client port 2181)
   ├─ id 1  clickhouse1.example.local
   ├─ id 2  clickhouse2.example.local
   └─ id 3  clickhouse3.example.local
```

## Files

| File | Purpose |
|---|---|
| [`config.xml`](config.xml) | Server config: ports (8123 HTTP, 9000 native, 9009 interserver), logging under `/data/log`, `remote_servers` and Keeper endpoints |
| [`keeper_config.xml`](keeper_config.xml) | ClickHouse Keeper: Raft members, storage paths under `/data/lib/clickhouse/coordination`, Prometheus metrics on `:9363/metrics` |
| [`config-docs.xml`](config-docs.xml) | Annotated upstream default config, kept for reference |

## Deploy

```bash
# on every node
sudo cp config.xml /etc/clickhouse-server/config.xml
sudo cp keeper_config.xml /etc/clickhouse-keeper/keeper_config.xml   # nodes 1–3
# set <server_id> in keeper_config.xml to 1, 2 or 3 per node
sudo systemctl enable --now clickhouse-keeper clickhouse-server
```

## Verify

```sql
SELECT cluster, shard_num, replica_num, host_name FROM system.clusters WHERE cluster = 'default';
SELECT * FROM system.zookeeper WHERE path = '/';
```

```bash
echo mntr | nc clickhouse1.example.local 2181 | grep -E 'zk_server_state|zk_followers'
```

> Hostnames are placeholders (`*.example.local`). Replace them with your own and add users/passwords in `users.xml` or `users.d/`, never in this repository.

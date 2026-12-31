# December 2026 - 11

![Figure 12-0: Datacenters for YugabyteDB YSQL](01%20-%20Images/figure-12-0.png)

Welcome to this edition of yugabyteDB Developer's Notebook (YDN). This month we answer the following question(s);



> My application runs on a yugabyteDB universe that spans regions. Every commit waits for a replica in another region, and I pay that latency all day long to protect against a region failure that almost never happens. I would happily lose the last second or two of writes in a real region failure, if normal commits ran at in-region speed and I had a readable copy somewhere else that I could make live with one statement. Do I need a second universe and xCluster for that, or is there something simpler ?

> *Excellent question ! Today the answer is a second universe and xCluster. This month we go further: we built and tested a working prototype that brings Apache Cassandra-style "datacenters" to yugabyteDB YSQL, inside ONE universe. Three SQL statements create a database whose commits stay in one region, with an asynchronous, readable copy in another region. One statement promotes the copy when a region is lost; one statement re-protects the database when the region returns; one statement moves it home again. Everything shown here was run on a real, 7 node, 3 region universe managed by yugabyteDB Anywhere, and there is a video and a demo application to go with it.*

> [!NOTE]
> **Watch the demonstration video:** https://www.youtube.com/watch?v=fyBSIvGi5Q4
>
> **Get the demo application:** https://github.com/farrell0/yugabytedb-ec-pub -- this GitHub repository contains the demo application only (the Flask web app, its SQL walk-through, and its configuration). The yugabyteDB server changes that implement datacenters are a prototype and are not part of that repository.



#### $\textcolor{#FF6633}{\Large\textbf{\textsf{Software versions}}}$

The primary software components used in this edition of YDN include yugabyteDB Anywhere (YBA) version 2026.1.3.3, and yugabyteDB (YB) version 2026.1.4.0 (commit `6ef8acbb`) with a prototype patch applied, loaded into YBA as a custom release. The demo application uses Python 3, Flask, and `psycopg2`. All of the steps below are run on one very large sized Mac Book Pro, or if you prefer, run these steps on Amazon Web Services (AWS), Google Cloud Platform (GCP), or another hyper-scaler. (Because this is a custom server build, yugabyteDB Aeon, yugabyteDB's managed service, is not an option this month.)

For isolation and (simplicity), we develop and test all systems inside virtual machines or emulated machines, using the desktop hypervisors VMware Fusion version 13.6.4, and/or UTM version 4.6.5. This month we run a single node of YBA, and 7 nodes of YB in 3 regions (3 nodes in east, 3 nodes in west, and 1 tie-breaker node in central), all on Ubuntu Desktop version 24.04 for ARM (aarch64). We also run a client node using Ubuntu Desktop version 24.04.



## 12.1   Terms and core concepts

### 12.1.1   Introduction: Multi-Region Commits Are Slow

![Figure 12-1: Where a commit waits, today and with datacenters](01%20-%20Images/figure-12-1.png)

A yugabyteDB universe that spans regions keeps a Raft quorum for every tablet. When the replicas of a tablet sit in different regions, every write must be acknowledged by a replica in another region before it commits. A transaction may need this more than once: the data tablets and the transaction status tablet each need a quorum. Between distant regions that is typically 40 milliseconds or more per round trip, on every commit. It is the price of zero data loss (a recovery point objective, RPO, of zero) when a region fails.

Many applications would rather pay that price differently. Regions rarely fail. When one does, losing the last second or two of writes is acceptable if, in exchange,

- every normal commit runs at in-region latency;
- a readable, nearly current copy exists in another region;
- that copy can be made the live database quickly, with one statement;
- the rest of the system keeps running while the failed region is down.

yugabyteDB already has the right engine for this: xCluster, asynchronous replication between two universes. But xCluster means two universes to provision, size, upgrade, monitor, back up and pay for; replication set up per database with the second universe's addresses and certificates; failover and failback driven by an outside runbook rather than by the database itself; and capacity in the second universe that sits mostly idle.

Asynchronous, readable, promotable copies in another region are a standard feature elsewhere: Oracle Data Guard (Maximum Performance mode), SQL Server Always On asynchronous-commit replicas, Aurora Global Database, Azure SQL active geo-replication, Db2 HADR in ASYNC mode, PostgreSQL hot standby with `pg_promote()`, MySQL InnoDB ClusterSet. Most of these need a second cluster or instance. Apache Cassandra does it inside ONE cluster, using datacenters (`NetworkTopologyStrategy` with `LOCAL_QUORUM`): writes are acknowledged in the local datacenter, and other datacenters are replicated asynchronously. That is the model this prototype brings to yugabyteDB YSQL.

### 12.1.2   A Datacenter Is a Named Subset of the Universe

A datacenter is a named set of one or more regions, with a replication factor:

**Example 12-1: Two datacenters and one replicated database -- the whole setup**
```sql
CREATE DATACENTER dc_east REGIONS ('east') REPLICATION FACTOR 3;
CREATE DATACENTER dc_west REGIONS ('west') REPLICATION FACTOR 3;
CREATE DATABASE ecdemo PRIMARY DATACENTER dc_east SECONDARY DATACENTER dc_west;
```

Under the covers, a datacenter is an ordinary YSQL tablespace. Its `replica_placement` names those regions, and a marker option labels it as a datacenter. The regions come from the placement yugabyteDB already tracks for every node (`cloud.region.zone`, which YBA sets from the provider's regions and zones). Nothing new is stored on the nodes, and no node is assigned anywhere by hand: a node belongs to a datacenter because of the region it already runs in.

**Example 12-2: The datacenters, as the universe sees them**
```
yugabyte=# SELECT name, regions, replication_factor, databases FROM yb_datacenters;
  name   |    regions    | replication_factor |    databases
---------+---------------+--------------------+------------------
 dc_east | {onprem.east} |                  3 | {ecdemo}
 dc_west | {onprem.west} |                  3 | {ecdemo_dc_west}
```

Databases that are not placed in a datacenter behave exactly as they do today, in the same universe. Applications that need zero data loss keep today's synchronous multi-region placement, database by database.

### 12.1.3   Primary and Secondary Datacenters

**Primary datacenter: commits stay in one region.** `PRIMARY DATACENTER dc_east` places everything of the database in that datacenter: tables, indexes, sequences and tablet leaders. It also turns on yugabyteDB's existing tablespace-local transaction status tables (`yb_force_tablespace_locality`), so even the commit record stays in the region. A commit now needs 2 of the 3 east replicas, and nothing outside east.

**Secondary datacenter: xCluster, now inside one universe.** `SECONDARY DATACENTER dc_west` creates a second database, named `<database>_<datacenter>` (here `ecdemo_dc_west`), in the other datacenter, and keeps it current with xCluster in automatic mode -- the same replication yugabyteDB uses between universes, with the source and target both in this universe. As a result,

- data AND DDL replicate automatically (`CREATE TABLE`, `CREATE INDEX`, and so on);
- the copy is readable at a consistent point in time (the xCluster safe time), typically a second or two behind;
- the copy is read-only, enforced by xCluster itself;
- sequences continue correctly after a promotion.

**The tie-breaker.** If all of east is lost, the universe itself must keep running so the copy can be promoted. That requires masters in at least three regions, one per region, so no datacenter ever holds a master majority. The test universe has masters on F2 (east), F5 (west) and F7 (central); F7 holds no data and exists only to break the tie.

**Example 12-3: Status of a primary and its copy**
```
yugabyte=# SELECT database, datacenter, role, partner, lag_ms, state
             FROM yb_datacenter_status;
    database    | datacenter |   role    |    partner     | lag_ms |    state
----------------+------------+-----------+----------------+--------+-------------
 ecdemo_dc_west | dc_west    | secondary | ecdemo         |   1881 | replicating
 ecdemo         | dc_east    | primary   | ecdemo_dc_west |   1884 | replicating
```

> [!NOTE]
> The output above is real, taken from the test universe while writing this article: a lag of about 1.9 seconds. That number is the trade-off, stated plainly. If the primary's region is lost, writes from roughly the last `lag_ms` may not have reached the copy. Applications that want a hard bound can set `yb_datacenter_max_lag`, which makes writes wait, then fail, if the copy falls further behind than allowed.

### 12.1.4   Recovery and Failback: One Statement Each

| Situation | Statement | Existing yugabyteDB machinery used |
|---|---|---|
| Region lost: make the copy live | `ALTER DATABASE ecdemo_dc_west PROMOTE AND RENAME` | xCluster failover task (restore to safe time) |
| Region back: clean up | `ALTER DATABASE ecdemo_dc_east DROP SECONDARY DATACENTER` | xCluster group deletion |
| Re-protect a database that has data | `ALTER DATABASE ecdemo ADD SECONDARY DATACENTER dc_east` | xCluster checkpoint, snapshot schedules, database clone |
| Planned move, no data loss | `ALTER DATABASE ecdemo SWITCHOVER AND RENAME` | xCluster switchover sequence |

`AND RENAME` swaps the names, so applications always connect to `ecdemo`, wherever it is. After a switchover or a promotion, the old primary becomes the copy and is renamed `ecdemo_dc_east`.

Re-protecting a database that already holds data normally means a backup to external storage, a restore, and then replication setup. Here it uses yugabyteDB's instant database clone inside the universe: checkpoint, clone, move the clone's tablets into the target datacenter, then replicate from the checkpoint. No backup storage, no second cluster, and no copy over a client connection.

The prototype also includes status views (`yb_datacenters`, `yb_datacenter_status`, and Datacenter and role columns in `\l+`), bounded data loss (`yb_datacenter_max_lag`) and bounded staleness (`yb_datacenter_max_staleness`), several secondaries per database (fan-out), `ALTER DATACENTER` and `SET PRIMARY DATACENTER`, global reference tables, and `ysql_dump` / `ysql_dumpall` support. All of it sits behind a feature flag, `--ysql_yb_enable_datacenters`, which is off by default.

### 12.1.5   Why It Is Safe: Built From Parts yugabyteDB Already Has

| Need | Existing feature used |
|---|---|
| Keep a database in one region | YSQL tablespaces with `replica_placement` |
| Keep the commit record in that region | tablespace-local transaction status tables |
| Copy data and DDL to another region | xCluster, automatic mode |
| Promote the copy | the xCluster failover task (restore to safe time) |
| Re-protect a database that has data | xCluster checkpoint, snapshot schedules, database clone |
| Planned switchover | xCluster's own switchover ordering |

The prototype is one patch against yugabyteDB 2026.1.4.0: 47 files, 3,835 lines added and 49 removed. About 70% of it is new code in three new files, most of that one PostgreSQL command file (`yb_datacenter.c`). The changes to xCluster itself are small, 82 lines in the master: they allow a source and target in the same universe (only for database-scoped groups where no target database is also a source), and they add a source-to-target database name map. There is no new storage format: a datacenter is a tablespace, its settings are per-database settings, and the new catalog functions arrive through yugabyteDB's standard YSQL migration mechanism.

The feature refuses operations that would break a pair, and each of these is tested: a primary and secondary sharing a region; placing a table outside its database's datacenter with a `TABLESPACE` clause; dropping a datacenter in use, or a database that is part of a pair; changing the managed settings by hand; datacenter statements inside a transaction block; and wrong-direction operations such as promoting a primary.

> [!NOTE]
> A few of the more interesting problems solved along the way, each found by running against a live universe: xCluster explicitly refuses a source and target in the same universe, and finds its target database by the SAME name as the source, so a name map was needed; automatic DDL replication replays raw query text, so explicit `TABLESPACE` clauses had to be refused; a database rename could leave other nodes' catalog caches stale for minutes until datacenter `ALTER DATABASE` forms were treated as global catalog changes; and sequences live in one universe-wide table, so placed databases get a larger sequence cache (a per-datacenter sequences table is the complete fix, and is future work).

### 12.1.6   Testing, Measured Results, and Limits

An end-to-end test suite ran against the 7 node, RF 3, YBA-managed universe: a 96 statement SQL regression test (whose output must match exactly, including 40 expected error messages) plus 40 live checks -- switchover with a writer inserting every 0.2 seconds throughout, region loss and promotion, re-protection by clone, node loss inside the primary datacenter, fan-out, guardrails, and turning the feature flag off and on at runtime. Two consecutive runs completed with 0 failures, about 10 minutes each.

| Operation (measured on the 7 node universe) | Time |
|---|---|
| Copy lag in steady state | 1 to 2 seconds |
| `PROMOTE AND RENAME` with a whole region down | 35 to 37 seconds |
| `ADD SECONDARY` on a database with data (clone, move, replicate) | 51 to 53 seconds |
| `SWITCHOVER AND RENAME` with a writer running, no committed row lost | 9 to 11 seconds |
| One node of three lost in the primary datacenter | writes continue after leader election |

This is a working prototype, not a product release. Known limits: replication is asynchronous by design; sequences use a large cache rather than a per-datacenter sequences table; switchover with several secondaries is refused; testing is a SQL regression file plus a shell end-to-end suite rather than yugabyteDB's own C++ and `yb_pg_regress` test schedules; and YBA manages the universe, but has no datacenter screens yet. Datacenters are managed with SQL.



## 12.2   Complete the following

In this section we run the demonstration application from the GitHub repository. It drives the whole lifecycle of a datacenter-placed database in nine steps, from the web browser, against the 7 node universe.

![Figure 12-2: The demonstration, nine steps, back where it started](01%20-%20Images/figure-12-2.png)

### 12.2.1   Prerequisites

- A yugabyteDB universe running a build with the datacenters prototype, with at least three regions and one master in each region. Set the tserver flag `ysql_yb_enable_datacenters=true`, and the master flag `enable_db_clone=true` (needed by `ADD SECONDARY` on a database that has data).
- A client machine with Python 3, `flask` and `psycopg2`.
- Passwordless ssh as root from the client to the nodes. Steps 5 and 7 stop and start the east region's yugabyteDB services, to simulate losing and recovering a whole region.

### 12.2.2   Step 1 -- Get the demo application and set properties.ini

**Example 12-4: Get the code**
```bash
git clone https://github.com/farrell0/yugabytedb-ec-pub.git
cd yugabytedb-ec-pub
```

The repository holds the Flask application (`60_index.py`), its web page and scripts (`44_static`, `45_views`), the slides shown on its Overview tab (`48_slides`), small helper libraries, and `20 - SQL/10 - SQL used in this demonstration.sql`, every statement the application runs, step by step, runnable by hand in `psql`. Edit `properties.ini` to match your universe:

**Example 12-5: The [demo] section of properties.ini**
```ini
[demo]
DEMO_DATABASE=ecdemo
REGION_PRIMARY=east
REGION_SECONDARY=west
DC_REPLICATION_FACTOR=3
HOSTS_EAST=F1-Yuga-C3N1,F2-Yuga-C3N2,F3-Yuga-C3N3
HOSTS_WEST=F4-Yuga-C7N4,F5-Yuga-C7N5,F6-Yuga-C7N6
HOSTS_CENTRAL=F7-Yuga-C7N7
```

The application uses its own database (here `ecdemo`, with one table, `t1`), and its copies, `ecdemo_dc_west` and, after a role change, `ecdemo_dc_east`. Datacenters are named `dc_<region>`.

### 12.2.3   Step 2 -- Start the application

**Example 12-6: Run it**
```bash
python3 60_index.py                # then browse to http://<client>:5055
```

On the Demonstration tab, click a numbered dot to select and run a step. The page has one pane per datacenter. Each pane follows whichever database is in that datacenter right now, so after a switchover the panes keep showing "the database in east" and "the database in west", and each lets you query `t1`, insert a row, or run any SQL.

### 12.2.4   Step 3 -- Run steps 0 through 4: create, check, switch over and back

**Step 0** resets everything and creates the database with Example 12-1 (the two `CREATE DATACENTER` statements run only if the datacenters are missing). It then creates `t1` and three rows on the primary ONLY, and waits for xCluster to create the table and deliver the rows in the copy:

**Example 12-7: Step 0, on a node in east, connected to ecdemo**
```sql
CREATE TABLE t1 (col1 text PRIMARY KEY, col2 text, col3 text, col4 text);

INSERT INTO t1 (col1, col2, col3, col4) VALUES
  ('row-01', 'alpha',   'written in dc_east', 'step 0'),
  ('row-02', 'bravo',   'written in dc_east', 'step 0'),
  ('row-03', 'charlie', 'written in dc_east', 'step 0');
```

**Step 1** reads both tables, each from a node in its own region, then writes to each. The write to the primary commits inside east; the write to the copy is refused, cleanly, because the copy is read-only.

**Step 2** is a planned switchover. It runs from database `yugabyte`, because `AND RENAME` renames `ecdemo` and we must not be connected to it. In roughly 13 seconds (including the application's own checks) the primary becomes read-only, the copy applies the last writes, the roles flip, and the name `ecdemo` moves with the writable side, now in west:

**Example 12-8: Steps 2 and 4**
```sql
ALTER DATABASE ecdemo SWITCHOVER AND RENAME;

SELECT datacenter FROM yb_datacenter_status WHERE database = 'ecdemo';
```

**Step 3** writes a row to `ecdemo` in west, and watches it appear in the copy, `ecdemo_dc_east`, a moment later; the copy in east now refuses writes. **Step 4** runs the same switchover statement again, and `ecdemo` returns home to east.

### 12.2.5   Step 4 -- Run steps 5 through 8: lose a region, promote, re-protect, go home

**Step 5** writes one last row, waits for it to reach the copy, then stops every tablet server in east, and east's master. The primary cannot be reached; the rest of the universe still answers (from F7 in central), and the copy in west still serves reads while its lag grows.

**Step 6** promotes the copy. It is restored to its last consistent xCluster point, becomes writable, and takes over the name `ecdemo`; the lost primary is renamed `ecdemo_dc_east`. A new row is then written in west:

**Example 12-9: Step 6, from a node in west**
```sql
ALTER DATABASE ecdemo_dc_west PROMOTE AND RENAME;
```

**Step 7** starts the east nodes again. The old primary still holds its half of the replication group, so it is cleaned up and dropped. Then one statement, connected to `ecdemo` (which now holds every row written during the demo), clones the live database into east and starts replication -- about a minute end to end in the application, including waiting for the east nodes to come back:

**Example 12-10: Step 7**
```sql
ALTER DATABASE ecdemo_dc_east DROP SECONDARY DATACENTER;
DROP DATABASE ecdemo_dc_east;

ALTER DATABASE ecdemo ADD SECONDARY DATACENTER dc_east;
```

**Step 8** switches over one last time: `ecdemo` is read-write in east again, `ecdemo_dc_west` is its read-only copy in west, and every row written during the demonstration is in both. Run step 0 to start the next iteration.

#### $\textcolor{#FF6633}{\Large\textbf{\textsf{Section summary}}}$

In this section we ran the demonstration application end to end: a database whose commits stay in one region, a readable copy in another region refusing writes, a planned switchover and switch back with no data loss, the loss of a whole region with the universe still running, a one statement promotion, a one statement re-protection by database clone once the region returned, and a final switchover that left everything where it started. The video at https://www.youtube.com/watch?v=fyBSIvGi5Q4 shows the same nine steps.



## 12.3   In this document, we reviewed or created

This month and in this document we detailed the following:

- Why multi-region commits are slow (a quorum in another region, on every commit), and the model many databases offer instead: an asynchronous, readable, promotable copy in another region -- delivered by Apache Cassandra inside one cluster, as datacenters.

- A working prototype of datacenters for yugabyteDB YSQL, inside one universe: `CREATE DATACENTER` (a named set of regions, implemented as a tablespace), and `CREATE DATABASE ... PRIMARY DATACENTER ... SECONDARY DATACENTER`, which keeps every commit in one region and maintains a read-only copy in another region with xCluster, now allowed within one universe.

- One statement each to promote the copy (`PROMOTE AND RENAME`), re-protect a database that has data using an in-universe database clone (`ADD SECONDARY DATACENTER`), and move home with no data loss (`SWITCHOVER AND RENAME`).

- Why the design is safe: built from existing yugabyteDB parts, a small change to xCluster itself, off by default behind a feature flag, guardrails, and an end-to-end test suite that passed twice on a 7 node, 3 region, YBA-managed universe, with measured lag, promotion, clone and switchover times.

- A nine step demonstration application, available at https://github.com/farrell0/yugabytedb-ec-pub (the demo application only), and a video of it, at https://www.youtube.com/watch?v=fyBSIvGi5Q4.

#### $\textcolor{#FF6633}{\Large\textbf{\textsf{Persons who helped this month}}}$

Kiyu Gabriel, David Bechberger

#### $\textcolor{#FF6633}{\Large\textbf{\textsf{Additional resources:}}}$

The demonstration video for this article,

> https://www.youtube.com/watch?v=fyBSIvGi5Q4

The demo application (demo application only),

> https://github.com/farrell0/yugabytedb-ec-pub

Free yugabyteDB training courses,

> https://university.yugabyte.com/users/sign_in

> Take any class, anyime, for free.

Jim Knicely's very excellent blog site,

> https://yugabytedb.tips/



#### $\textcolor{#FF6633}{\Large\textbf{\textsf{This document is located here,}}}$

> https://www.yugabitten.com/62%20-%20Monthly%20articles/2026-12%20-%20Datacenters%20for%20YugabyteDB%20YSQL/12%20-%20Datacenters%20for%20YugabyteDB%20YSQL.pdf

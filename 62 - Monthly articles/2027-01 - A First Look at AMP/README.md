# January 2027 - 12

![Figure 01-0: A first look at AMP](01%20-%20Images/figure-01-0.png)

Welcome to this edition of yugabyteDB Developer's Notebook (YDN). This month we answer the following question(s);



> I keep hearing about AMP, and "serverless Postgres" from Yugabyte. What is it, what are its moving parts, and what does it feel like to use ? Can I really get a MongoDB-compatible document database from it, next to my regular PostgreSQL databases ?

> *Excellent question ! AMP is Yugabyte's Agentic Postgres Platform: PostgreSQL that you ask for, rather than install. You pick a team pool, ask for a cluster, choose an engine (plain PostgreSQL, an AI database, Oracle or SQL Server compatibility, or DocumentDB), and get a running endpoint in moments. Branch it, copy-on-write, in seconds. Snapshot it, back it up, and let AI agents drive all of it through an MCP server. This month we take a guided tour: the goals, the object model, the moving parts, a set of small utilities that show what is running, and then, end to end, a DocumentDB cluster that answers both mongosh and psql.*

> [!IMPORTANT]
> **Please read this first.**
>
> - **AMP is currently in controlled release, as a SaaS, inside yugabyteDB Aeon.** That is THE way to use AMP today.
> - **Please visit Jim Knicely's blog, which is way better than my/this blog,** for the real, supported, getting-started path, where Claude Code drives AMP through its hosted MCP server:
>   https://yugabytedb.tips/get-started-with-amp-mcp-connect-claude-code-to-serverless-postgres/
> - **This article performs operations on a LOCAL install of AMP, in a personal lab.** That install is pre-release software. Everything shown here (screens, names, ports, topology, utilities, versions, features) is subject to change, is forward looking, is not a product commitment, is not supported, is not a deployment recommendation, does not describe how the SaaS is built or run, may not match what you see in Aeon, may change by the time you read this, may not appear in any release in this form, and is offered only for learning and curiosity. (And there are probably 10 other disclaimers we should list. Consider them listed.)



#### $\textcolor{#FF6633}{\Large\textbf{\textsf{Software versions}}}$

The primary software components used in this edition of YDN include a pre-release, local build of AMP; yugabyteDB (YB) version 2026.1.3.3 as AMP's storage foundation, managed by yugabyteDB Anywhere (YBA) version 2026.1.3.3; k3s version 1.37.4 (a small, single node Kubernetes distribution); PostgreSQL 19 endpoints with the DocumentDB 1.2, pgvector 0.8.7 and pg_cron 1.6.8 extensions; and the MongoDB shell, mongosh, version 2.5.10. All of the steps below are run on one very large sized Mac Book Pro. (If you just want to use AMP, skip all of this and use yugabyteDB Aeon, per the note above.)

For isolation and (simplicity), we develop and test all systems inside virtual machines, using the desktop hypervisor VMware Fusion version 13.6.4. This month we run 3 nodes of YB, one node running k3s and AMP, and one client node, all on Ubuntu Desktop version 24.04 for ARM (aarch64).



## 1.1   Terms and core concepts

### 1.1.1   The Goals of AMP: Serverless PostgreSQL, and More

Most teams do not want to run a database. They want a database. AMP's goal is to make PostgreSQL something you ask for, use, branch, and throw away, the way you use compute in the cloud:

- **Serverless PostgreSQL.** Ask for a cluster and get a PostgreSQL 19 endpoint. Compute is sized for you (Small, Medium, Large, or Custom), and can be resized. You do not pick hosts, install packages, or plan disks.

- **Compute separated from storage.** An endpoint (the running Postgres) is stateless. Its data lives in a storage foundation: a distributed, resilient yugabyteDB universe. Endpoints come and go; the data stays. Restart an endpoint, or move it, and the data is simply there.

- **Branching.** Fork a database, zero-copy and copy-on-write, at any point in time. A branch is ready in seconds, no matter how large the database, and costs nothing until it changes. Every developer, every test run, every AI agent experiment can have its own full copy of production-shaped data.

- **Many engines, one platform.** Every cluster is PostgreSQL, and an engine decides which extensions come with it: plain PostgreSQL 19; an AI database (pgvector, Apache AGE, pg_cron); Oracle compatibility; SQL Server compatibility; and DocumentDB, a MongoDB-compatible document database. More extensions can be added per branch.

- **Multitenancy.** Shared pools give each team or business unit its own space, governing its own clusters, on shared foundations.

- **Built for agents.** AMP has a REST API and an MCP (Model Context Protocol) server, so AI assistants such as Claude Code can create clusters, branch them, and run tasks. The UI ships with agents of its own: Architect, Voyager (migrations), Perf Advisor, and Nexus.

- **Protected.** Snapshots, backups to S3-compatible storage, and point-in-time branching are part of the platform, not an afterthought.

### 1.1.2   The AMP Object Model

![Figure 01-1: The AMP object model](01%20-%20Images/figure-01-1.png)

AMP has a small number of objects, nested in a clear hierarchy:

| Object | What it is | In our lab |
|---|---|---|
| **Foundation** | storage and topology; where the data actually lives | a 3 node yugabyteDB universe |
| **Shared pool** | a team, business unit, or tenant; owns its clusters | `lab-pool` |
| **Cluster** | one Postgres database, with an engine | `demo1`, `docdb1`, ... |
| **Branch** | a zero-copy, copy-on-write fork of a cluster's data; every cluster starts with `main` | `main`, `docdb-dev` |
| **Endpoint** | Postgres compute serving one branch, read-write or read-only | one pod per endpoint |

Alongside these sit **snapshots** (named points in time), **backups** (copies to S3-compatible object storage), and **tasks** (the record of every long running operation, such as creating a cluster or a branch).

The AMP web UI tells the same story on its home page, and keeps the platform model in view in the lower left corner of every page:

![Figure 01-2: The AMP web UI home page (local, pre-release install)](01%20-%20Images/figure-01-2.png)

A shared pool is where clusters are created. Our lab has one, `lab-pool`, holding three clusters:

![Figure 01-3: Shared pools](01%20-%20Images/figure-01-3.png)

> [!NOTE]
> If you have worked with yugabyteDB, notice what a "cluster" means here. In AMP, a cluster is one Postgres database, as seen by your application. The yugabyteDB universe underneath, with its nodes and replication, is the foundation. One foundation serves many pools, and one pool holds many clusters.

### 1.1.3   Our Lab Install Topology (Subject to Change)

![Figure 01-4: Our local lab install of AMP](01%20-%20Images/figure-01-4.png)

Our local install has four parts. Again: this is a lab, the layout is ours, and it says nothing about how the SaaS is built.

- **Foundation, E1 to E3.** A 3 node, replication factor 3 yugabyteDB universe, managed by YBA, holding all of AMP's data: the database pages of every branch, and AMP's own metadata.

- **A1, one ARM Linux virtual machine** (8 vCPU, 32 GB of memory) running k3s, a lightweight, single node Kubernetes. We split AMP into three Kubernetes namespaces:
  - `ns-amp-webui`, the AMP web UI;
  - `ns-amp-core`, the AMP controller (REST API) and the MCP server;
  - `ns-endpoints`, where AMP places the Postgres endpoints it creates, one pod per endpoint, each with its own ports.

- **MinIO,** an S3-compatible object store, also on A1, as the target for AMP backups.

- **C2, a client virtual machine,** with a browser, `psql`, `mongosh`, Python, and a set of small utilities. Everything is reachable from C2: the UI, the REST API, the MCP server, and every endpoint, on both its SQL port and, for DocumentDB clusters, its MongoDB port.

### 1.1.4   Small Utilities That Show What Is Running

To make a moving system easy to see, we wrote a set of small, numbered shell scripts, run from C2. They read AMP's REST API, k3s, and the endpoints themselves, and they never change anything (except 20 and 21, which start and stop the AMP services).

| Script | What it does |
|---|---|
| `20 - boot amp.sh`, `21 - stop amp.sh` | start or stop the AMP services on A1 (never the virtual machines themselves) |
| `22 - get amp status.sh` | one screen health check: VM, foundation, k3s, MinIO, controller, MCP, UI, every endpoint |
| `24 - list pg endpoints.sh`, `25 - list inactive endpoints.sh` | every endpoint: cluster, branch, role, size, port |
| `26 - list documentdb endpoints.sh` | DocumentDB endpoints, with ready to paste MongoDB and psql connection strings |
| `30 - run psql.sh` | pick an endpoint from a menu, then open psql on it |
| `31 - endpoint report.sh`, `32 - check all endpoints.sh` | log in to each endpoint and report version, sessions, databases, and timings |
| `34 - run mongo shell.sh` | pick a DocumentDB endpoint, print a cheat sheet of common commands, then open mongosh |
| `40 - show pods.sh` to `43 - show network endpoints.sh` | Kubernetes views: node, pods per namespace, CPU and memory, services and ports |

Here is the status check. Everything green, from the foundation up:

![Figure 01-5: 22 - get amp status.sh](01%20-%20Images/figure-01-5.png)

And the same system seen from Kubernetes: the node, then each of the three namespaces. In `ns-endpoints` there is one pod per endpoint, labeled with the AMP cluster and branch it serves. Note the two `docdb1` endpoints; more on those in the next section.

![Figure 01-6: 40 - show pods.sh](01%20-%20Images/figure-01-6.png)

> [!NOTE]
> Look at the CPU RESERVED column: 99%. Our single A1 node is small, and with four endpoints running, its CPU is fully booked. A real deployment spreads endpoints over many nodes, and a serverless platform can scale idle endpoints down. In a lab, you simply stop an endpoint you are not using.

Finally, a check that logs in to every endpoint and runs a query. Four clusters and branches, each answering in milliseconds:

![Figure 01-7: 32 - check all endpoints.sh](01%20-%20Images/figure-01-7.png)

### 1.1.5   DocumentDB: a MongoDB-Compatible Database, on PostgreSQL

DocumentDB is an open source, MongoDB-compatible document database built on PostgreSQL. Documents are stored in PostgreSQL tables, as BSON, and a gateway speaks the MongoDB wire protocol, so MongoDB drivers and tools such as mongosh work unchanged.

On AMP, DocumentDB is one of the engines you can pick for a cluster. A DocumentDB endpoint has two front doors: a MongoDB port for your MongoDB drivers, and the usual SQL port, both reaching the SAME data. And because it is an AMP cluster, everything else comes along for free: branching, snapshots, backups, and a distributed storage foundation.

![Figure 01-8: DocumentDB on AMP, one cluster, two front doors](01%20-%20Images/figure-01-8.png)



## 1.2   Complete the following

In this section we create a DocumentDB cluster, look at it in the UI and with our utilities, use it from mongosh, branch it, and then read the same documents through SQL.

### 1.2.1   Step 1 -- Create a DocumentDB cluster

From the Cluster (Fleet) page, click **New cluster**. The Create cluster wizard has four steps: Cluster, Extensions, Compute, and Review. On the first step, pick the engine, the shared pool, and a name:

![Figure 01-9: Create cluster, step 1, choose the DocumentDB engine](01%20-%20Images/figure-01-9.png)

The DocumentDB engine pre-selects its extensions: documentdb, pgvector and pg_cron. Add any others you like; you can also add more later, per branch:

![Figure 01-10: Create cluster, step 2, extensions](01%20-%20Images/figure-01-10.png)

Next, size the read-write endpoint and set a password for it. AMP does not store the password, so keep your own copy:

![Figure 01-11: Create cluster, step 3, compute](01%20-%20Images/figure-01-11.png)

> [!TIP]
> The password field accepts either a password (8 to 128 characters) or a SCRAM-SHA-256 verifier. A verifier lets you set a password without ever sending it in plain text, and it is also handy in a lab when you want to use a simple password that would otherwise be refused.

Review, and create. Behind the wizard is AMP's REST API, the same API the MCP server uses; an AI agent creating a cluster goes through exactly the same steps. In our lab we created the cluster `docdb1` through that same API, on a small, 2 vCPU endpoint.

### 1.2.2   Step 2 -- See it in the UI

The Cluster page shows the cluster's branch tree and the endpoints serving each branch: engine DocumentDB, the `main` branch with its extensions, and its read-write compute, with a copy-ready psql command:

![Figure 01-12: The docdb1 cluster, its main branch and endpoint](01%20-%20Images/figure-01-12.png)

### 1.2.3   Step 3 -- Find the MongoDB connection strings

The UI shows the SQL port. For the MongoDB port, run script 26. It finds every DocumentDB endpoint, checks that its MongoDB port answers, and prints connection strings that are ready to paste, both MongoDB and SQL:

![Figure 01-13: 26 - list documentdb endpoints.sh](01%20-%20Images/figure-01-13.png)

### 1.2.4   Step 4 -- Use it from mongosh

Script 34 shows a menu of running DocumentDB endpoints, prints a short cheat sheet of common mongosh commands, then opens mongosh on the endpoint you pick. The connection string is the one shown by script 26:

**Example 1-1: Connect with mongosh, directly**
```bash
mongosh "mongodb://admin:password@A1-Amp-local:30428/?tls=true&tlsAllowInvalidCertificates=true&authMechanism=SCRAM-SHA-256"
```

We load a small collection, then query it. All of this is everyday MongoDB:

**Example 1-2: Create and load a collection**
```javascript
use labdb
db.people.insertMany(
   Array.from({length: 1000}, (_, i) => ({
      _id: i, name: "user" + i, age: 20 + (i % 50), tags: ["a","b","c"].slice(0, i % 4) })))
db.people.createIndex({age: 1})
```

![Figure 01-14: 34 - run mongo shell.sh, then mongosh](01%20-%20Images/figure-01-14.png)

Filters, projections, sorts, limits, indexes, and the aggregation pipeline all work as you would expect. The gateway reports itself as MongoDB 7.0 to the drivers.

> [!NOTE]
> Our local endpoints use a self-signed certificate, hence `tlsAllowInvalidCertificates=true`. Do not do that with real data. The user `admin`, with the password `password`, exists only in this lab.

### 1.2.5   Step 5 -- Branch it

On the Cluster page, click **New branch**, pick a parent branch, and name it; here, `docdb-dev`, from `main`. In seconds, the branch exists, with its own endpoint (and so its own MongoDB and SQL ports), holding everything `main` held at that moment, without copying a byte of it.

Then we change both sides. On the branch, we add one document and remove 200; on `main`, we add a different document:

**Example 1-3: Change the branch and main, independently**
```javascript
// on docdb-dev (MongoDB port 30638)
db.people.insertOne({_id: 5000, name: "only-on-branch"})
db.people.deleteMany({age: {$lt: 30}})            // 200 documents

// on main (MongoDB port 30428)
db.people.insertOne({_id: 9001})
```

**Example 1-4: Each branch sees only its own changes**
```
main       countDocuments()  -> 1001      first _id 0     last _id 9001
docdb-dev  countDocuments()  ->  801      first _id 10    last _id 5000 (only-on-branch)
```

This is the power of branching for document data: a developer, a CI test run, or an AI agent can work against a full copy of real data, change anything, and throw it away, with the original untouched. We also restarted endpoints along the way; the data, kept in the foundation, was simply there when each endpoint came back.

### 1.2.6   Step 6 -- Read the same documents through SQL

The SQL front door reaches the same collections. They are PostgreSQL tables, in the database `documentdb`, and the DocumentDB extension offers functions to read them:

**Example 1-5: Collections, seen from psql**
```
$ psql "host=A1-Amp-local port=31655 user=admin password=password dbname=documentdb"

documentdb=> SELECT database_name, collection_name FROM documentdb_api_catalog.collections;
 database_name |  collection_name
---------------+-------------------
 labdb         | system.dbSentinel
 labdb         | people

documentdb=> SELECT count(*) FROM documentdb_api.collection('labdb', 'people');
 count
-------
  1001

documentdb=> SELECT documentdb_core.bson_to_json_string(document) AS doc
             FROM documentdb_api.collection('labdb', 'people') LIMIT 3;
                                 doc
--------------------------------------------------------------------------------------------
 { "_id" : { "$numberInt" : "0" }, "name" : "user0", "age" : { "$numberInt" : "20" }, "tags" : [  ] }
 { "_id" : { "$numberInt" : "1" }, "name" : "user1", "age" : { "$numberInt" : "21" }, "tags" : [ "a" ] }
 { "_id" : { "$numberInt" : "2" }, "name" : "user2", "age" : { "$numberInt" : "22" }, "tags" : [ "a", "b" ] }
```

The same query on the branch's SQL port (31040) returns 801. One cluster, two APIs, and every branch has both.

#### $\textcolor{#FF6633}{\Large\textbf{\textsf{Section summary}}}$

In this section we created a DocumentDB cluster with the AMP wizard, found its MongoDB and SQL connection strings, loaded and queried documents from mongosh, made a zero-copy branch and changed it independently of `main`, and read the same documents through SQL. Not one host was installed, not one disk was sized, and not one database server was configured by hand.



## 1.3   In this document, we reviewed or created

This month and in this document we detailed the following:

- That AMP, Yugabyte's Agentic Postgres Platform, is in controlled release today as a SaaS in yugabyteDB Aeon, and that Jim Knicely's article is the place to start: https://yugabytedb.tips/get-started-with-amp-mcp-connect-claude-code-to-serverless-postgres/

- The goals of AMP: serverless PostgreSQL, compute separated from storage, zero-copy branching, many engines (PostgreSQL, AI database, Oracle and SQL Server compatibility, DocumentDB), multitenancy, snapshots and backups, and an API and MCP server built for AI agents.

- The AMP object model: foundation, shared pool, cluster, branch, endpoint, with snapshots, backups and tasks alongside.

- A local, pre-release lab install of AMP: a 3 node yugabyteDB foundation, one k3s node with three namespaces (web UI, controller and MCP, endpoints), MinIO for backups, and a client node.

- A set of small utilities that show the system, and their output: status, pods, endpoint checks, DocumentDB connection strings, and a mongosh launcher.

- End to end, a DocumentDB cluster: created, inspected, used from mongosh, branched, and read through SQL.

#### $\textcolor{#FF6633}{\Large\textbf{\textsf{Persons who helped this month}}}$

Kiyu Gabriel, David Bechberger

#### $\textcolor{#FF6633}{\Large\textbf{\textsf{Additional resources:}}}$

Jim Knicely's article, Get Started with AMP MCP: Connect Claude Code to Serverless Postgres (start here),

> https://yugabytedb.tips/get-started-with-amp-mcp-connect-claude-code-to-serverless-postgres/

yugabyteDB Aeon, where AMP is in controlled release,

> https://cloud.yugabyte.com/

The DocumentDB open source project,

> https://github.com/documentdb/documentdb

Free yugabyteDB training courses,

> https://university.yugabyte.com/users/sign_in

> Take any class, anyime, for free.

Jim Knicely's very excellent blog site,

> https://yugabytedb.tips/



#### $\textcolor{#FF6633}{\Large\textbf{\textsf{This document is located here,}}}$

> https://www.yugabitten.com/62%20-%20Monthly%20articles/2027-01%20-%20A%20First%20Look%20at%20AMP/01%20-%20A%20First%20Look%20at%20AMP.pdf

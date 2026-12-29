# RattleDB design (proposal)

Everything here is open to change.

## Shape

| Part | What it is |
|---|---|
| `rattledb` server | A program you run; it keeps the data on disk and answers clients over TCP |
| `rattledb-client` crate | What a Rattle program uses to talk to the server |

## Data model

A keyspace holds tables. A table has a primary key made of a partition key, which decides where a row lives, and optional clustering columns, which order rows inside a partition.

## Wire protocol

The first version speaks a subset of the CQL binary protocol, version 4, so that existing CQL drivers and tools can talk to it: `STARTUP`, `OPTIONS`, `QUERY`, `PREPARE`, `EXECUTE`, `RESULT` and `ERROR`.

## Storage

Writes go to a commit log, then to an in-memory table that is flushed to sorted files on disk. Compaction merges those files in the background. After a crash, the commit log is replayed.

## First version

| In | Left out for now |
|---|---|
| One node | Replication and clustering |
| Create table, insert, select by partition key, delete | Secondary indexes, joins, transactions |
| Text, integer, boolean and blob columns | Collections and user types |
| Sign in with a password over TLS | Roles and permissions |

## Steps

1. CQL frame codec, with tests that refuse malformed frames.
2. Commit log and recovery.
3. In-memory table, sorted files and compaction.
4. The queries of the first version.
5. The server, then the client crate.
6. Proofs, starting with the frame codec and recovery.

## Later

One thread per processor core owning its own share of the data, then replication across nodes.

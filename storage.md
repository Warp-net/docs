---
title: Local Storage
description: Where a Warpnet node keeps its data, how the database is encrypted with a key derived from your login and password, how keys are laid out, and what expires on its own.
---

# Local Storage

Every member node keeps its owner's data in an encrypted database on the owner's own disk: posts, profile, follows, chats, media, settings and the node's share of the replicated stores. This page covers where that database lives, how it is encrypted, how keys are organised, what is deleted automatically, the outbox for offline peers, and the in-memory database of the echo node. The first sections are for users and operators; the rest is for developers.

## Overview

| Topic | Answer |
|---|---|
| Engine | [BadgerDB](https://github.com/dgraph-io/badger) v4, an embedded key-value store |
| Encryption | Always on, with a key derived from your login and password |
| Location | `~/.warpdata` on Linux and macOS; `%LOCALAPPDATA%\warpdata` on Windows |
| One database per | Network (`warpnet`, `testnet`) and database directory name |
| Who stores data on disk | Member nodes: the desktop app and the remote node |
| Who keeps its data in memory only | The echo node, relays and moderators |
| Backup or export | **Settings → Where is my data?** in the desktop app: export a `.zip` snapshot, import one, delete the data (see [Backup](#backup-and-export)) |

## Where data lives

The application directory depends on the operating system ([`config/config.go`](https://github.com/Warp-net/warpnet/blob/main/config/config.go)):

| OS | Application directory |
|---|---|
| Linux, macOS | `$HOME/.warpdata` |
| Linux, Snap package | `~/snap/warpnet/current/.warpdata` (Snap sets `$HOME` to the snap's own data directory) |
| Windows | `%LOCALAPPDATA%\warpdata` (the node exits if the variable is missing) |

Inside it, the database path is built from the network and the database directory name, and the database adds a `v0` folder:

```text
<application dir>/<network>/<database dir>/v0
```

With the defaults (`--node.network=warpnet`, `--database.dir=storage`) that is `~/.warpdata/warpnet/storage/v0`. A typical tree:

```text
~/.warpdata/
├── fontconfig.conf        Linux desktop app outside Snap (font settings for the window)
├── warpnet/               main network
│   ├── ws-noise.key       remote node only
│   └── storage/
│       └── v0/
│           ├── run.lock   written after the first successful login
│           └── ...        BadgerDB files
└── testnet/
    └── storage/
        └── v0/
```

| Setting | Flag | Environment variable | Default |
|---|---|---|---|
| Network | `--node.network` | `NODE_NETWORK` | `warpnet` (`mainnet` is accepted as an alias) |
| Database directory name | `--database.dir` | `DATABASE_DIR` | `storage` |

There is no configuration file: settings come from flags and environment variables. Running on testnet, or with another `--database.dir`, gives a completely separate database.

`ws-noise.key` is the remote node's static key for the encrypted dashboard channel. It is a plain file readable only by its owner (mode `0600`) and sits outside the encrypted database.

In the project's Docker images the node runs as `root`, so the data is under `/root/.warpdata`; mount a volume there to keep it across container restarts.

> **Warning:** BadgerDB locks its directory, and the desktop app allows only one running instance. Two nodes cannot share one database directory.
{: .warning }

## Which nodes store what

| Node | Database | Replicated stores |
|---|---|---|
| Desktop app (member) | Encrypted BadgerDB on disk | Stats and rating, inside the same database |
| Remote node (member) | Encrypted BadgerDB on disk | Stats and rating, inside the same database |
| Echo node (member, test bot) | Encrypted BadgerDB **in memory** | Stats and rating, in memory |
| Relay | No BadgerDB; in-memory datastores for the peerstore and DHT | Rating only, in memory |
| Moderator | No BadgerDB; in-memory datastores | Rating only, in memory |

Relays and moderators lose their state on restart and get their rating view back from peers, see [Synchronization](synchronization.md#startup-and-recovery).

## Encryption at rest

The database is opened only after login, with a key derived from your credentials ([`security/kdf.go`](https://github.com/Warp-net/warpnet/blob/main/security/kdf.go), [`security/aes.go`](https://github.com/Warp-net/warpnet/blob/main/security/aes.go)):

```text
salt = SHA-256("warpnet/kdf/v1/database-key" || 0x00 || login)
key  = Argon2id(password, salt, time=1, memory=64 MiB, threads=4, length=32 bytes)
```

- The 32-byte key is passed to BadgerDB as its encryption key and is never written to disk.
- BadgerDB encrypts its files with AES (a 32-byte key selects AES-256) in CTR mode. It encrypts data with internal data keys, which are themselves protected by this key and rotated every 10 days (BadgerDB's default).
- A wrong login or password fails to open the database and is reported as "wrong username or password".
- The database key depends only on login and password. Networks are kept apart by directory, not by key.
- Your node's private key is kept inside the database. A new account derives it from this key and the network; an older account derives it from login, password **and** network. See [Security](security.md).
- The recovery phrase is this key written as 24 words. It opens the database without the password.
- A change of login and password, or a reset with the recovery phrase, moves the database to the key of the new pair: BadgerDB writes its key registry again under the new key, and the data files stay as they are ([`database/local-store/db.go`](https://github.com/Warp-net/warpnet/blob/main/database/local-store/db.go)). The old pair and the old phrase no longer open it.

If you forget the login or password and have no recovery phrase, the database cannot be decrypted. Without the database, a restore brings back only what other nodes keep: see [Backup and restore](user-guide/backup-and-restore.md#restore-without-a-backup).

## Engine settings

From [`database/local-store/db.go`](https://github.com/Warp-net/warpnet/blob/main/database/local-store/db.go):

| Setting | On disk | In memory (echo node) |
|---|---|---|
| Synchronous writes | off | off |
| Compression | ZSTD | Snappy (BadgerDB's default) |
| Index cache | 256 MiB | 256 MiB |
| Block cache | 512 MiB | 512 MiB |
| Compactors | 4 | 2 |
| Value-log garbage collection | at login, then every hour | not run |
| Directory watcher | every second | not run |

With synchronous writes off, BadgerDB does not force each write to disk. A power loss or OS crash can lose the most recent writes.

## Lifecycle

1. **Start.** The node prepares the database but does not open it yet. It checks whether `run.lock` exists in the database folder; if not, this is a first run.
2. **Login.** The key is derived and the database opened. The first time it opens, `run.lock` is written.
3. **Running.** Value-log garbage collection runs once when the database opens and then every hour, repeating while BadgerDB finds something to rewrite (discard ratio 0.5, a one-second pause between rounds). Every second the node checks that `run.lock` is still there; if the folder has been emptied while the node runs, the node crashes with `database: folder was emptied` instead of carrying on with a blank database.
4. **Logout or shutdown.** The database is closed. Logging in again reopens it.

## Key layout

BadgerDB is a flat, byte-sorted key-value store. Warpnet builds path-like keys with a prefix builder ([`prefix-tree.go`](https://github.com/Warp-net/warpnet/blob/main/database/local-store/prefix-tree.go)):

```text
/<NAMESPACE>[/<SUBPREFIX>...]/<root id>/<range>/<id>[/<id>...]
```

- **Namespace:** upper-case, one or more per repository, for example `/TWEETS`.
- **Root ID:** what the entries are grouped by: a user ID, a tweet ID (replies, counters), a destination node ID (outbox) or a network root (users).
- **Range:** the literal `fixed`, the literal `none`, or a number.
- **IDs:** ULIDs, hashes or peer IDs.

### Fixed and sortable keys

Most listed entities are written twice. A post, for example:

```text
/TWEETS/{userId}/fixed/{tweetId}                 -> the sortable key below
/TWEETS/{userId}/9223370241376375807/{tweetId}   -> the post as JSON
```

(The number is the reversed timestamp of a post made at 00:00 UTC on 24 November 2026.)

The **fixed** key finds an item by ID. The **sortable** key carries a reversed timestamp, `MaxInt64 - unixMillis`, zero-padded to 19 digits, so a plain prefix scan returns the newest items first. Scans refuse a prefix containing `fixed` and skip any `fixed` key they meet, so listings never return an item twice. A reply is stored as a post under its parent post's ID instead of a user ID.

### Users

User rows are grouped by network ([`database/user-repo.go`](https://github.com/Warp-net/warpnet/blob/main/database/user-repo.go)):

```text
/USERS/USER/None/fixed/{userId}        -> the sortable key below
/USERS/USER/{root}/{rtt}/{userId}      -> the profile as JSON
/USERS/NODE/{nodeId}                   -> the sortable key of the user on that node
```

- `{root}` is `warpnet/`, `mastodon/`, `threads/` or `nostr/`: the user's network name with a trailing slash, so a scan of one network never reaches another whose name starts the same way. A row is stored as, for example, `/USERS/USER/warpnet//125000/{userId}`. A user without a network tag, or from any other network, is stored under `None`.
- `{rtt}` is the round-trip time to the user's node in milliseconds when the row was written; 125000 when none was measured. The owner's own row uses the largest 64-bit value.
- When an update changes a user's network, the row moves to the new root in the same transaction.
- A user ID stays bound to the first node ID stored for it; an update that names another node is refused.
- Who-to-follow reads the root of the requested network first, then `None`, skipping offline users and users of other networks, and stops after 5,000 rows per request.

### Listing

Prefix scans are paginated. A page holds 20 items by default and at most 1,000. The scan returns an opaque cursor for the next page, or the literal `end` when the prefix is exhausted.

## Namespaces

| Prefix | Contents |
|---|---|
| `/AUTH` | The owner record (user ID, node ID, login, creation time) |
| `/USERS` | Profiles: the owner's and every user this node has seen, plus an index by node ID |
| `/TWEETS` | Posts and replies, an index of replies by their author (`/TWEETS/REPLIES`), edits, post, reply, retweet and view counters, retweeters, viewers, posts blocked by a moderation verdict |
| `/TIMELINE` | The owner's home timeline |
| `/REACTIONS` | Reaction totals, per-emoji counts, who reacted, the posts each user reacted to |
| `/POLLS` | Per-option vote counters and each voter's choice |
| `/FOLLOW` | Followings, followers, their counts, pending follow requests |
| `/SUBSCRIPTIONS` | Users whose posts the owner subscribed to (the bell on a profile), indexed both ways |
| `/BLOCKS`, `/MUTES` | Users the owner blocked or muted |
| `/FILTERS` | The owner's content filters |
| `/BOOKMARKS` | Bookmarked posts |
| `/NOTIFICATIONS` | Notifications |
| `/CHATS`, `/MESSAGES` | Direct chats and their messages |
| `/MEDIA` | Images and videos |
| `/CHATMEDIA` | Chat attachments |
| `/SPONSOREDMEDIA` | Per-buyer marked copies of paid media and image hashes of paid posts |
| `/ORDERS`, `/ORDERPAYERS` | Orders for paid posts and the buyer node bound to each payer address |
| `/WALLETS` | Public wallet addresses per chain and user |
| `/SETTINGS` | Notification settings and node settings (gateway, rate limits, sponsored content, network, wallet, Meshtastic) |
| `/ALIASES` | Paired mobile devices |
| `/OUTBOX` | Writes waiting for an offline peer (see below) |
| `/DELIVERY` | Delivery mark of each forwarded object: `pending`, `delivered` or `expired` (see below) |
| `/NODES` | The libp2p peerstore, DHT records and the peer blocklist (nodes of users the owner blocked) |
| `/STATS/DAYS` | Replica of the stats CRDT |
| `/RATING/DAYS` | Replica of the rating CRDT |
| `/ECHO_SEEN` | Echo node only: events it has already answered |

The repositories are in [`database/`](https://github.com/Warp-net/warpnet/tree/main/database), one file per area.

## What expires on its own

Some entries are written with a time-to-live and BadgerDB drops them automatically:

| Data | Kept for |
|---|---|
| Notifications | 24 hours |
| Paired devices | 72 hours, renewed each time the device pairs again; all pairings are revoked when the node starts |
| Cached images and videos from other users | 7 days |
| Posts fetched from another node while browsing its profile | 30 days |
| Outbox messages | 30 days |

Your own content (posts, chats, timeline, settings, bookmarks, follows) has no expiry. A blocked user's node stays on the peer blocklist until the owner unblocks the user.

The replicated stores clean up separately: counters of posts older than 30 days and rating records past their retention are dropped day by day, see [Synchronization](synchronization.md#day-dags).

## Outbox

When a member node sends a write to another node (a follow, a reply to someone's post, a reaction, a chat message and any other route that is not a read), the write is first stored in the outbox and then sent ([`core/stream/outbox.go`](https://github.com/Warp-net/warpnet/blob/main/core/stream/outbox.go), [`database/outbox-repo.go`](https://github.com/Warp-net/warpnet/blob/main/database/outbox-repo.go)).

```text
/OUTBOX/{destinationNodeId}/{messageId}   -> route, body, timestamp (JSON)
/DELIVERY/{objectId}                      -> pending | delivered | expired
```

- If the peer confirms, the entry is deleted.
- The handler answers the caller before the send, so a slow or offline peer never holds the UI. If the peer is offline or the send fails, the entry stays.
- A write whose body has an `id` (a reply, retweet, quote, chat message and so on) also gets a delivery mark under `/DELIVERY/{id}`, written in the same transaction as the entry: `pending` when it is queued (kept for 31 days), `delivered` when the peer confirms it, `expired` when the entry expires. Settled marks are kept. Clients read them with `/private/get/delivery`; the stored tweet or message itself is not changed.
- Queued writes are retried when the peer connects, every 5 minutes, and when the node starts.
- If the peer answers with a rate-limit error, that route stays queued for the next attempt.
- The same write queued twice in a row for the same peer is stored once.
- Read requests are never queued.
- Entries expire after 30 days if the peer never comes back.

## Media

Images and videos are stored inside BadgerDB as base64 strings, under `/MEDIA/IMAGES/{userId}/{key}` and `/MEDIA/VIDEOS/{userId}/{key}`, where `key` is the hex SHA-256 of the stored data. The same content therefore always gets the same key. Your own media is kept until deleted; media fetched from other users is cached for 7 days. Chat attachments use `/CHATMEDIA` with the same layout.

There is no separate file store for media. Another user's image is fetched from that user's node over a stream when it is viewed, checked, and then cached locally.

## Backup and export

The desktop app exports, imports and erases the database itself ([`cmd/node/member/app.go`](https://github.com/Warp-net/warpnet/blob/main/cmd/node/member/app.go), [`database/local-store/db.go`](https://github.com/Warp-net/warpnet/blob/main/database/local-store/db.go)):

- **Export** works while the node runs. Badger streams a consistent snapshot into a fresh database in a temporary folder next to the live one, opened with the same options and so the same encryption key; the snapshot's files are then stored uncompressed in a `.zip`. Copying the live files instead could catch them mid-write.
- **Import** runs only with the database closed: the app stops the node, unpacks the archive into `<dir>.import`, checks that it holds a Badger manifest and key registry, renames the current folder to `<dir>.<YYYYMMDD-HHMMSS>`, moves the unpacked one into place and relaunches.
- **Delete** stops the node, removes the folder and every `<dir>.<suffix>` folder beside it (the leftovers of imports) and relaunches into first-run sign-up.

The remote node's dashboard shows only where the folder is; on a server, copy it by hand. The database directory can be copied while the node is **stopped**. An archive or a copy can only be opened with the login and password it was made with, or with the recovery phrase of that time.
- The node ID is reproducible: the same login and password give the same node key on any machine. A sign-up on a new, empty database still starts a new profile with a new user ID; **Restore account** looks for the old one on other nodes instead.
- The wallet seed is not stored in the database: it is derived from the account's first node key, the network and the first login. A change of login and password keeps the same wallet; a restore on an empty device does not bring it back.

See [Backup and restore](user-guide/backup-and-restore.md) for the user-facing procedure.

## In-memory database of the echo node

The echo test node ([`cmd/node/member/echo-member.go`](https://github.com/Warp-net/warpnet/blob/main/cmd/node/member/echo-member.go)) opens BadgerDB with `local_store.DefaultOptions().WithInMemory(true)`. In this mode:

- nothing is written to disk and everything is lost on exit;
- no `run.lock` is written, and neither garbage collection nor the directory watcher runs;
- encryption is still configured with a key derived from the echo node's fixed login and password.

The echo node opens its database before login so it can seed its fixed owner; opening a database that is already running is a no-op, so the seeded data is kept.

## Packages

| Package | Role |
|---|---|
| [`database/local-store`](https://github.com/Warp-net/warpnet/tree/main/database/local-store) | The BadgerDB wrapper: open with a derived key, transactions, counters, paginated scans, TTL, GC, the prefix builder |
| [`database`](https://github.com/Warp-net/warpnet/tree/main/database) | The repositories, plus `NodeRepo`, which adapts the store to the `go-datastore` interface for libp2p and the CRDT stores |
| [`database/datastore`](https://github.com/Warp-net/warpnet/tree/main/database/datastore) | Thin aliases over `go-datastore` and the IPFS blockstore helpers used by the CRDT stores |

## See also

- [Synchronization](synchronization.md)
- [Security](security.md)
- [Backup and restore](user-guide/backup-and-restore.md)
- [Running a node](user-guide/running-a-node.md)
- [Member node architecture](member-node-architecture.md)

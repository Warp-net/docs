---
title: Peer Discovery
description: How a Warpnet node finds other nodes - the bootstrap list, the Kademlia DHT and rendezvous, the BitTorrent Mainline DHT, gossip announcements, mDNS and inbound requests - and how it filters and ranks them.
---

# Peer Discovery

Warpnet has no directory server, so every node has to find its peers itself. This page explains where a node learns about other nodes, what it does with each one it finds, and how it decides which connections to keep. It is mostly for developers and node operators; the transport underneath is in [Network](network.md).

## Sources at a glance

| Source | What it delivers | Runs on | Code |
|---|---|---|---|
| Bootstrap list | The first peers to dial and the starting point of the DHT | every role | [`config/config.go`](https://github.com/Warp-net/warpnet/blob/main/config/config.go) |
| DHT | Peers added to the Kademlia routing table, and providers of the network's rendezvous key | every role; only members and relays pass them to discovery | [`core/dht/dht.go`](https://github.com/Warp-net/warpnet/blob/main/core/dht/dht.go) |
| Mainline DHT | Nodes behind NAT met on a board in the BitTorrent Mainline DHT or knocking on this node, connected directly by a hole punch and then picked up by the DHT | members | [`core/dht/external`](https://github.com/Warp-net/warpnet/tree/main/core/dht/external) |
| PubSub gossip | Peer announcements on `/warpnet/discovery/1.0.0` | every role publishes; members and relays use what they receive | [`core/pubsub/gossip.go`](https://github.com/Warp-net/warpnet/blob/main/core/pubsub/gossip.go) |
| mDNS | Nodes on the same local network | members | [`core/mdns/mdns.go`](https://github.com/Warp-net/warpnet/blob/main/core/mdns/mdns.go) |
| Meshtastic radio | Nodes heard on a LoRa mesh, connected directly by a hole punch agreed over the radio | members with a Meshtastic board | [`core/meshrelay/meshrelay.go`](https://github.com/Warp-net/warpnet/blob/main/core/meshrelay/meshrelay.go) |
| Inbound info requests | Any peer that asks this node for `/public/get/info/0.0.0` | members and relays | [`core/handler/info.go`](https://github.com/Warp-net/warpnet/blob/main/core/handler/info.go) |

All sources except the bootstrap list feed one queue in the discovery service ([`core/discovery/discovery.go`](https://github.com/Warp-net/warpnet/blob/main/core/discovery/discovery.go)), which a single worker drains. Moderator nodes do not run the discovery service: they keep a DHT routing table, take part in rendezvous, publish their own gossip announcements and forward the topic, but act on nothing they hear. The mobile apps do not discover peers; see [Network](network.md#what-the-mobile-apps-do).

Only nodes on the same network and major version can connect at all, because the private-network key is derived from both (see [Network](network.md#the-pre-shared-key-is-public)). A peer that is discovered but does not share the key fails at the connect step.

## Bootstrap nodes

A bootstrap node is any address in a node's bootstrap list, not a type of node. The built-in list is three relay nodes run by the project on one host, `207.154.221.44`, each reachable over IPv4 and IPv6:

| Network | Ports |
|---|---|
| `warpnet` | TCP 4001, 4002, 4003 |
| `testnet` | TCP 4011, 4022, 4033 |

A member node picks its bootstrap list in this order:

1. the list saved in the node's own network settings (`/private/post/settings/network/0.0.0`, the Settings screen);
2. `--node.bootstrap <multiaddr>,<multiaddr>` or `NODE_BOOTSTRAP`, which replaces the built-in list;
3. the built-in list for `warpnet` or `testnet`.

The list is read when the node starts. Relay and moderator nodes use only 2 and 3. Anyone can run a relay node (`cmd/node/relay`) and point their nodes at it; see [Network](network.md#keeping-the-projects-hosts-out-of-the-path).

What a node does with its bootstrap list:

- Adds the addresses to its peerstore permanently and seeds the DHT with them, then bootstraps and refreshes the routing table.
- Pings each bootstrap peer through the DHT. If an address answers with a different peer ID than configured, the node drops the configured ID from its routing table and peerstore and records the address under the actual ID.
- Uses the list as static relays for AutoRelay: a node behind NAT tries its bootstrap nodes first, and also every peer in its peerstore that offers the relay protocol ([`core/node/options.go`](https://github.com/Warp-net/warpnet/blob/main/core/node/options.go)). A node skips its own ID in the list.
- On a member node: gives them the highest connection priority at start (see [Peer prioritisation](#peer-prioritisation)) and hands the same list to a phone during pairing.

The project's bootstrap nodes run the relay binary. A relay answers `/public/get/info/0.0.0` with type `relay` and carries no user profile, so discovery never syncs a user from it.

## DHT and rendezvous

Every node role runs the Kademlia DHT (go-libp2p-kad-dht) in server mode under a network-specific protocol prefix, `/warpnet` or `/testnet` ([`core/dht/internal`](https://github.com/Warp-net/warpnet/tree/main/core/dht/internal)); the mobile apps run it as a client. Nodes of the other network cannot share a routing table with it.

- Only directly connected peers enter the routing table and are asked in lookups. A peer reached only through a relay stays out, so a lookup never sends the node into a relayed dial.
- Peers in the routing table are protected from connection trimming. A peer leaves the table when its last direct connection closes.
- Besides the bootstrap list, the DHT bootstraps from every directly connected peer, so a node that lost its bootstrap nodes can still refresh its table.

| Setting | Value |
|---|---|
| Bucket size | 50 |
| Routing table refresh | every hour |
| Record max age | 1 hour |
| Provider record cache | 256 entries, 8 hours |

Two things feed discovery from the DHT on members and relays:

- **Routing table additions.** When a peer enters the routing table, its ID is handed to discovery. The connect step then uses whatever addresses the peerstore has for it.
- **Rendezvous.** Once the DHT has bootstrapped, a node advertises itself as a provider of the namespace `warpnet/rendezvous/<network>` (for example `warpnet/rendezvous/warpnet`) and looks up other providers of the same namespace: right away and then every 10 minutes, up to 50 peers per lookup. It skips itself, peers without addresses, peers it is already connected to and peers its rating excludes, stores the found addresses for 8 hours and hands each peer to discovery. Advertising needs at least one peer in the routing table. A failed attempt is retried after 30 seconds; a successful one is renewed every 3 hours.

Member nodes keep the DHT's records and their peerstore in their local database, so known peers survive a restart. Relay and moderator nodes keep them in memory.

To find the addresses of a peer by its ID, a node uses what it has if it is already directly connected to the peer; otherwise it asks the Kademlia DHT and, on a member node, then the [Mainline DHT](#mainline-dht).

## Mainline DHT

Two member nodes behind NAT usually cannot dial each other, and without help they talk through a relay. To connect them directly, member nodes also use the BitTorrent Mainline DHT, the public DHT that BitTorrent clients use ([`core/dht/external`](https://github.com/Warp-net/warpnet/tree/main/core/dht/external)). Relays, moderators and the mobile apps do not join it.

The Kademlia DHT and the Mainline DHT sit behind one facade ([`core/dht/dht.go`](https://github.com/Warp-net/warpnet/blob/main/core/dht/dht.go)). The Mainline side knows nothing about libp2p: it stores Ed25519 keys and address strings, and the facade turns them into peers.

What the node keeps in the Mainline DHT:

- **Joining.** The node listens on a random UDP port, IPv4 only, as a passive client: it sends queries but does not answer other nodes' queries or store their data. It bootstraps from the public BitTorrent routers built into the [anacrolix/dht](https://github.com/anacrolix/dht) library, such as `router.bittorrent.com`, and keeps its Mainline routing table in the database, so the next start is faster. If no Mainline node answers, it tries again every minute.
- **NAT type.** The node pings up to 8 Mainline nodes and reads the address they saw it from; at least two must report the same IP. If they all report the node's own UDP port, the NAT is `preserved`, or `public` when that IP is on a local interface; if they agree on another port, it is `remapped`; if the ports differ, it is `symmetric`. This is measured on UDP and assumed to hold for TCP.
- **Address record.** Every 30 minutes the node publishes a signed record as a BEP 44 mutable item under its own Ed25519 key: its public IPv4 address with its TCP port, its other public IPv4 addresses (no relay addresses), its NAT type and the time. A record older than 2 hours is rejected.
- **Board.** The same record goes onto a board of 32 slots per hour. The board's key is derived from the network name, so every node of the network can read and write it; each record on it is signed with its node's own key and checked on read. A slot holds the merged list of the records written to it.
- **Mailbox.** To ask a peer to punch, a node writes its own record into the peer's mailbox, 4 slots derived from the peer's key. A knock is valid for 90 seconds. Each node reads its mailbox every 20 seconds. A node knocks on the same peer at most once in 10 minutes.

How the facade uses it:

1. **Board.** Every 5 minutes while the node has fewer than 10 direct peers, and every 30 minutes after that, it reads the board of the current hour. For each node there it is not directly connected to, it knocks and hands the node to the hole puncher.
2. **Knocks.** Every node found in the mailbox goes to the hole puncher, so both sides dial each other at about the same time.
3. **Lookup by ID.** When Kademlia does not find a peer, the facade looks up the peer's address record. A public peer's addresses go back to the caller. A peer behind NAT is knocked and handed to the hole puncher instead, and the caller gets "not found": a dial of its own would only wait behind the punch. libp2p asks for a peer on every dial attempt and a traversal takes 10 to 30 seconds, so concurrent lookups of one peer share a single traversal, at most 4 traversals run at once, and a peer with no record is not looked up again for 2 minutes.
4. **Filters.** It skips itself, peers its rating keeps out of the DHT, and pairs in which both sides are behind symmetric NAT.

The hole puncher ([`core/holepunch/puncher.go`](https://github.com/Warp-net/warpnet/blob/main/core/holepunch/puncher.go)) knows nothing about where peers come from. It takes a peer's addresses, drops relay addresses and, for 90 seconds, dials the peer directly every 2 seconds until a direct connection exists. Since the other side dials too, the TCP SYNs often cross; the transport settles that case itself (see [Network](network.md#tls-camouflage)). After identify the punched peer enters the Kademlia routing table, which hands it to discovery like any other DHT peer.

In the NAT lab ([`tests/natlab`](https://github.com/Warp-net/warpnet/tree/main/tests/natlab)), pairs of cone and restricted NATs, and cone against symmetric, connect in about 17.5 seconds. Restricted against symmetric and symmetric against symmetric do not connect. On the live Mainline DHT, reading the board takes up to two minutes, so two new nodes behind NAT find each other a few minutes after they start.

## PubSub gossip

The gossip topic `/warpnet/discovery/1.0.0` is the main discovery source. Every role publishes on it:

- The message lists the publisher's own peer ID and addresses, plus up to 10 peers it is currently connected to, with their addresses.
- The first announcement goes out when gossip starts and the next one a minute later. Each following interval is 5 seconds longer than the last, up to 30 minutes, plus a random 0 to 59 seconds.

Members and relays hand every peer in a received announcement to discovery. Moderators subscribe only to forward the topic.

## mDNS

Member nodes announce themselves on the local network with libp2p's mDNS service under the name `warpnet` and hand every local peer they hear to discovery. Both networks use the same service name; the private-network key keeps them from connecting.

## Meshtastic radio

A member node with a [Meshtastic](https://meshtastic.org) LoRa board ([`core/meshrelay`](https://github.com/Warp-net/warpnet/tree/main/core/meshrelay), built on [`Warp-net/meshrelay`](https://github.com/Warp-net/meshrelay)) announces itself on the board's `warpnet` channel and hears other nodes there. This is experimental and off by default.

For every peer heard on the radio:

1. If the node already has a direct (not relayed) connection, the peer goes straight to discovery.
2. Otherwise the node calls `Connect`. If that gives a direct connection, the peer goes to discovery.
3. If `Connect` fails or the connection is only relayed, the two nodes agree over the radio on a session and a start time (`PUNCH_REQ`, `PUNCH_ACK` or `PUNCH_NACK`) and dial each other at that moment, a simultaneous TCP open through both NATs. On success the peer goes to discovery.
4. A peer in dial backoff is skipped.

Peers found this way enter discovery under the source `meshtastic`, so the logs tell them apart from mDNS. The board is opened in the background: a missing or misconfigured board only logs an error and the node runs without radio. A board lost later is not reconnected until the next start. If the channel at the configured index is not named `warpnet`, the node logs a warning, because other nodes will not hear it.

Set the board in **Settings → Meshtastic** or with `--node.meshrelay.device` and `--node.meshrelay.channel`. Step-by-step setup: [Meshtastic radio](user-guide/meshtastic.md).

## Inbound info requests

When any peer calls `/public/get/info/0.0.0`, the serving node (member or relay) also treats the caller as discovered, with the address the call came from. Peers whose addresses are already in the peerstore are skipped, so two nodes asking each other for info do not loop.

## The discovery pipeline

```mermaid
flowchart TD
    S[DHT, gossip, mDNS, Meshtastic, info request] --> Q{own ID or empty?}
    Q -- no --> L{per-IP rate limit}
    L -- allowed --> B[(queue, 128)]
    B --> K{blocklisted?}
    K -- no --> C[connect: PSK + Noise]
    C --> A{known alias?}
    A -- no --> I[ask /public/get/info]
    I --> R{relay, gateway or moderator?}
    R -- no --> U{user known and online?}
    U -- no --> G[ask /public/get/user, store user]
```

The diagram shows a member node.

### Before the queue

Every source goes through the same entry checks:

1. Empty peer IDs and the node's own ID are dropped.
2. The sighting is reported to the [rating](rating.md) engine, which records a peer that turns up too often.
3. A per-IP leaky bucket limits how often one address may be heard: by default a burst of 64 and 32 per 10 seconds. The bucket is chosen by the first IP in the peer's addresses (for a relayed address, the relay's IP). Peers handed over without any address, which includes everything the DHT delivers, share one bucket. On a member node the owner can change both numbers in the rate-limit settings (`discovery_burst`, `discovery_per_ten_sec`); they take effect when the node next starts. Relay nodes use the defaults.
4. The peer enters a 128-slot queue. If the queue is full, the new sighting is dropped together with 1 to 12 of the oldest queued entries.

### Member nodes

For each queued peer the member node:

1. Skips it if its peer ID is on the blocklist.
2. Connects to it. This is where the private-network key, Noise and the connection gater apply. A peer that cannot be reached is dropped.
3. If the peer is a device paired with a node this node has already asked for info (an alias), raises its connection priority to the maximum and stops.
4. Asks it for `/public/get/info/0.0.0`. A node that answers with an error, or whose info has no owner, is dropped.
5. Remembers the peer's aliases (its paired devices; up to 10 entries, for 24 hours), and sets its connection priority from the reachability it reported.
6. Stops if the peer is a relay, the bridge gateway this node uses, or a moderator. None of them carry a user profile to sync.
7. Stops if a user with this node ID is already stored and not marked offline.
8. Asks for the owner's profile over `/public/get/user/0.0.0`, measures the round-trip time, and creates the user locally or updates the existing record. The user is marked online.

A user is marked offline when a stream to their node fails with `node is offline`; the next time discovery meets that node, step 7 lets the profile be fetched again.

### Relay nodes

Relays do less: connect, check the alias cache (4096 entries, 72 hours), ask for info, set the connection priority and remember aliases. They keep no blocklist and store no users.

If the queue stays empty for 30 minutes on a member (5 minutes on a relay), the node logs `discovery: stalled`.

## Peer prioritisation

Connections are managed by libp2p's connection manager. By default it starts trimming at 50 connections down to 20, with a one-hour grace period for new connections. On a member node the owner can change `network_low_water` and `network_high_water` in the rate-limit settings (the low mark must stay below the high one; it is capped at half of the high mark); they take effect when the node next starts. When the manager trims, peers with the lowest tag values go first. Two tags add up:

| Tag | Values | Set when |
|---|---|---|
| Reachability | 100 for bootstrap nodes and aliases; otherwise from the reachability a peer reports: public 90, unknown 60, private 30 | at start for bootstrap nodes (member nodes only), after the info request for others; a new value is ignored if the tag changed within the last 30 seconds |
| Rating | trusted 60, watched 30, degraded 10, floor 1 | on connect and every 30 seconds |

The [rating](rating.md) also filters peers outside the connection manager:

| Effect | Floor tier | Watched and degraded tiers |
|---|---|---|
| DHT | kept out of the routing table, out of query results and out of rendezvous results; the routing table is swept every 30 seconds | stay |
| Gossip | score below the graylist threshold, messages are no longer read | negative score, no place in the gossip mesh |
| Stream rate limits | 10% of each route's allowance | 50% (watched), 25% (degraded) |
| Media in tweets and replies they deliver | dropped | kept |

A peer the node has no evidence about counts as trusted. A low rating slows a peer down and deprioritises it; its connections are not refused.

## Blocklist

Member nodes keep a peer blocklist in their database ([`database/node-repo.go`](https://github.com/Warp-net/warpnet/blob/main/database/node-repo.go)). A blocked peer is:

- skipped by discovery;
- refused by the connection gater on outgoing dials and on incoming connections once Noise has revealed its peer ID;
- disconnected and removed from the peerstore by a sweep every 10 seconds;
- blacklisted in GossipSub.

When a blocked peer reaches the node through a relay, the node also asks that relay to stop connecting the peer to it (see [Network](network.md#relay-reservation-refusals)).

Blocking a user in the app (`/private/post/settings/block/0.0.0`) puts that user's node on the blocklist; unblocking removes it. Users on bridged networks are the exception: the bridge gateway node they come through is never put on the blocklist (see [Bridges](bridge.md)).

## Reconnects and caching

- **Peer addresses.** Members persist their peerstore, so known peers are dialable after a restart. Addresses learned through rendezvous expire after 8 hours; bootstrap addresses never expire.
- **Reconnect.** When a peer connects again, the node clears its offline mark at once (otherwise a peer that failed a stream is skipped for 30 seconds), flushes any writes queued for it in the outbox and re-applies its rating tag. See [Protocol](protocol.md#outbox-for-offline-peers).
- **Relays.** AutoRelay waits 5 minutes before trying a relay again after a failed reservation, and drops relay candidates older than 5 minutes.
- **Periodic refresh.** Gossip announcements and rendezvous lookups keep running for the node's lifetime, so a node that lost all its peers finds them again without a restart.

## See also

- [Network](network.md): transport, NAT traversal, relays
- [Protocol](protocol.md): routes, envelopes, gossip topics
- [Rating](rating.md): how peers are rated
- [Relay node architecture](relay-node-architecture.md): the relay node
- [Running a node](user-guide/running-a-node.md): flags and configuration

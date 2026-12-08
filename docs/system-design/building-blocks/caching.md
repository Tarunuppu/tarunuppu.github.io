---
sidebar_position: 6
title: Not doing the work twice
sidebar_label: "Caching: Not doing the work twice"
hide_table_of_contents: true
---

# Not doing the work twice

<Updated date="2026-10-10" />

<Topics tags={['Cache types', 'CDN', 'Cache-aside', 'Write-through / write-back', 'Read-through', 'Eviction (LRU/LFU/TTL)', 'Cache stampede', 'Hot keys', 'Invalidate on write', 'Cache versioning', 'Request coalescing']} />

The fastest work is the work you never do. A **cache** stores the result of something expensive — a database query, a computation, a fetch from far away — so the next request for it gets the answer immediately instead of paying the full cost again. That's the whole idea, and it's one of the highest-leverage moves in system design.

The catch is that a cache is a second, faster *copy* of your data — and the moment you keep a copy, you take on a handful of problems the original never had. Four, really: where that copy lives, how it keeps up with the original as data changes, what gets thrown out when it runs out of room, and what happens when a crowd rushes the same entry at once.

## Where the cache lives

- **External cache** — the most common one: a dedicated cache that sits between the application and the database, taking load off the database and serving hot data with less latency.
- **In-process cache** — the cache lives in the memory of the application server itself. Faster still, because the data is local and there's no network call — but each server instance has its own copy, which makes them hard to keep consistent with each other.
- **Client-side cache** — the data is kept right where it's needed, so there's no network call at all. Fastest of the lot; the cost is that you have less control over the cached copy. Think of a browser caching UI assets, or a Redis client caching cluster metadata so it can decide which node to talk to.
- **CDN** — a cache placed close to the user, geographically. We met it in [the distance lesson](./distance-and-failure) as a way to cut latency; seen as a cache, it works like this: a request goes to the nearest CDN, which checks whether the content is cached. If it is, the CDN serves it without ever touching the origin. If it isn't, the CDN fetches it from the origin, stores a copy, and serves it — so the next user in that region gets it instantly.<Sidenote>CDNs can cache some dynamic content now, but their bread and butter is static media — images, video, scripts, stylesheets. Examples: Cloudflare, Akamai.</Sidenote>

## How reads and writes flow

A cache sitting next to a database raises an obvious question: when data is read *or* written, how do you keep the cache and the database in sync — both holding the same, up-to-date data? There are four standard patterns — two mostly about how reads work, two about how writes work — and in practice you pair one of each.

| Pattern | How it works | The trade |
| --- | --- | --- |
| **Cache-aside** (lazy loading) | The app checks the cache — a hit returns the value; a miss reads the database, stores the result in the cache, then returns it. | The most common pattern, with the app doing the work itself. A miss is *slower* than no cache at all — you pay the cache check and then the database read. |
| **Read-through** | The app only ever talks to the cache; on a miss the *cache itself* reads the database, stores the value, and returns it. | Like cache-aside's read, except the cache does the loading instead of the app. CDNs work this way. |
| **Write-through** | The app writes to the cache, which *synchronously* writes on to the database before returning. | Reads are always fresh, but writes are slow (you wait for both), and if the database write fails after the cache write, the two fall out of sync. Use it when you need fresh data every time. |
| **Write-behind** (write-back) | The app writes to the cache, which flushes to the database *asynchronously* a little later. | Writes are extremely fast — but if the cache dies before it flushes, that data is gone. Use it when write throughput matters more than the odd lost write. |

## Keeping the copy current

The moment the database changes, the cached copy is wrong. Five ways to handle that, and the first is to not create the problem.

**Don't cache it.** A copy only stays in step with the original if the write waits for it, and for a cache you almost never pay that: putting the cache on the write path reintroduces the latency the cache existed to remove. For a read that genuinely cannot be stale, skip the cache and read the database.

**Invalidate on write.** Update the database, then delete the cache entry; the next read misses and repopulates it. This is the standard advice, and it has a failure mode worth knowing. When the database behind the cache has [read replicas](../patterns/scaling-reads), the read that repopulates can land on a replica that hasn't received the change yet.

<figure className="diagram" id="stale-repopulation-diagram">
<svg viewBox="0 0 700 248" width="700" height="248" role="img" aria-label="A timeline with three lanes: leader, follower and cache. First the row is updated on the leader. Second the cache entry is deleted. Third a read misses the empty cache. Fourth the follower, still behind, serves the old value. Fifth that old value is stored back into the cache. The replication from leader to follower is shown as a dashed line that only arrives after all of this, labelled arrives too late.">
  <defs>
    <marker id="cache-race-arrow" markerWidth="9" markerHeight="9" refX="6" refY="3" orient="auto" markerUnits="userSpaceOnUse"><path d="M0,0 L7,3 L0,6 Z" className="d-accent" /></marker>
  </defs>
  <text className="d-text" x="14" y="50" fontSize="12" textAnchor="start">Leader</text>
  <text className="d-text" x="14" y="118" fontSize="12" textAnchor="start">Follower</text>
  <text className="d-text" x="14" y="186" fontSize="12" textAnchor="start">Cache</text>
  <rect className="d-fill" x="104" y="28" width="104" height="36" rx="5" />
  <rect className="d-stroke" x="104" y="28" width="104" height="36" rx="5" strokeWidth="1.5" />
  <text className="d-text" x="156" y="50" fontSize="10.5" textAnchor="middle">row updated</text>
  <rect className="d-fill" x="222" y="164" width="104" height="36" rx="5" />
  <rect className="d-stroke" x="222" y="164" width="104" height="36" rx="5" strokeWidth="1.5" />
  <text className="d-text" x="274" y="186" fontSize="10.5" textAnchor="middle">entry deleted</text>
  <rect className="d-fill" x="340" y="164" width="104" height="36" rx="5" />
  <rect className="d-stroke" x="340" y="164" width="104" height="36" rx="5" strokeWidth="1.5" />
  <text className="d-text" x="392" y="186" fontSize="10.5" textAnchor="middle">read misses</text>
  <rect className="d-fill" x="458" y="96" width="104" height="36" rx="5" />
  <rect className="d-accent-stroke" x="458" y="96" width="104" height="36" rx="5" strokeWidth="2" />
  <text className="d-text" x="510" y="118" fontSize="10.5" textAnchor="middle">serves old value</text>
  <rect className="d-fill" x="576" y="164" width="104" height="36" rx="5" />
  <rect className="d-accent-stroke" x="576" y="164" width="104" height="36" rx="5" strokeWidth="2" />
  <text className="d-text" x="628" y="186" fontSize="10.5" textAnchor="middle">old value stored</text>
  <path className="d-stroke" d="M156,66 V78 H604" strokeWidth="1.3" strokeDasharray="4 4" />
  <line className="d-stroke" x1="604" y1="78" x2="604" y2="92" strokeWidth="1.3" strokeDasharray="4 4" markerEnd="url(#cache-race-arrow)" />
  <rect x="322" y="71" width="116" height="14" fill="var(--ifm-background-color)" />
  <text className="d-text" x="380" y="82" fontSize="10.5" textAnchor="middle">replication in flight</text>
  <text className="d-text" x="612" y="112" fontSize="10.5" textAnchor="start">arrives too late</text>
  <line className="d-stroke" x1="104" y1="228" x2="680" y2="228" strokeWidth="0.75" strokeDasharray="2 3" />
  <text className="d-text" x="680" y="222" fontSize="10" textAnchor="end">time →</text>
  <circle cx="108" cy="24" r="10" fill="var(--ifm-background-color)" />
  <circle className="d-accent-stroke" cx="108" cy="24" r="10" strokeWidth="1.5" />
  <text className="d-label" x="108" y="28" fontSize="11.5" fontWeight="600" textAnchor="middle">1</text>
  <circle cx="226" cy="160" r="10" fill="var(--ifm-background-color)" />
  <circle className="d-accent-stroke" cx="226" cy="160" r="10" strokeWidth="1.5" />
  <text className="d-label" x="226" y="164" fontSize="11.5" fontWeight="600" textAnchor="middle">2</text>
  <circle cx="344" cy="160" r="10" fill="var(--ifm-background-color)" />
  <circle className="d-accent-stroke" cx="344" cy="160" r="10" strokeWidth="1.5" />
  <text className="d-label" x="344" y="164" fontSize="11.5" fontWeight="600" textAnchor="middle">3</text>
  <circle cx="462" cy="92" r="10" fill="var(--ifm-background-color)" />
  <circle className="d-accent-stroke" cx="462" cy="92" r="10" strokeWidth="1.5" />
  <text className="d-label" x="462" y="96" fontSize="11.5" fontWeight="600" textAnchor="middle">4</text>
  <circle cx="580" cy="160" r="10" fill="var(--ifm-background-color)" />
  <circle className="d-accent-stroke" cx="580" cy="160" r="10" strokeWidth="1.5" />
  <text className="d-label" x="580" y="164" fontSize="11.5" fontWeight="600" textAnchor="middle">5</text>
</svg>
<figcaption>Invalidate-on-write, defeated by replication lag. Steps ① and ② are both correct, which is what makes this hard to spot. The damage happens at ④ and ⑤: a value the leader has already replaced gets written back into the cache <em>after</em> the invalidation has fired, so nothing is left to clear it again.</figcaption>
</figure>

Every read after that is confidently wrong, until something unrelated overwrites the key or a TTL expires.

**Cache versioning.** Closes that hole by changing what a key means. Instead of one key per row, keep two:

| Key | Holds | Example |
| --- | --- | --- |
| `<id>.version` | the current version number | `stop-4417.version` → `24` |
| `<id>.<version>` | the value at that version | `stop-4417.24` → the board |

A read fetches the version, then the value at that version. A write deletes nothing: it updates the database, then bumps the version atomically (`INCR stop-4417.version` → `25`), the same ever-climbing counter [the contention lesson](../patterns/contention) uses to catch a conflicting write. The next reader asks for `stop-4417.25`, misses, and loads it fresh. Every entry is immutable, and "current" becomes a pointer the writer controls, which leaves the failure above nowhere to happen.

Three conditions come with it. The read that fills a new version must come from the leader, or from a replica known to have caught up past that version, or you have written stale data under a fresh version number. Bump the version *after* the database commits, never before. And old version keys are never read again but still occupy memory, so give them a TTL. The bump also starts a stampede of its own, which is the next section's problem.

**Accept eventual consistency.** For feeds, metrics, and analytics, a slightly stale value is perfectly fine.

**Set a TTL.** Expiring keys bounds how stale data can get; it shrinks the problem without removing it.

## What gets thrown out: eviction

A cache has limited room, so when it fills up it has to drop something. The policy is how it chooses:

- **LRU (least recently used)** — evict whatever hasn't been touched for the longest. Typically backed by a linked list.
- **LFU (least frequently used)** — evict whatever is asked for *least often*. A good fit for things like trending videos or a top-playlist.
- **FIFO (first in, first out)** — evict whatever was inserted earliest, like a queue. Generally a poor choice: it can throw out a key that's still hot simply because it arrived first.
- **TTL (time to live)** — not an eviction policy on its own, but related: it sets how long a key may live before it expires.

## What breaks under load

Caching introduces its own failure modes, and they tend to show up exactly when the cache is working hardest.

**Cache stampede (thundering herd).** A single hot key expires, and in that instant every request for it misses at once and slams the database together.<Sidenote>Same shape as the retry "thundering herd" in the distance lesson: many clients converging on one struggling resource at the same moment.</Sidenote> Two defences:

- **Request coalescing (single-flight)** — let just *one* request go fetch the value from the database and populate the cache; every other request for that key waits for it, then reads the fresh cache entry. The same move works one layer out: application servers can collapse their in-flight requests for a key into one call to the *cache*, which shields the cache from a herd of hits rather than the database from a herd of misses.
- **Cache warming** — predict which hot keys are about to expire and refresh them *before* they do. Only possible when keys carry a TTL you can see coming.

**Hot keys.** A few keys get the overwhelming majority of the traffic, and a single hot key can overload one cache node badly enough to take it down. Three defences:

- **Replicas (cache fan-out)** — deliberately break the rule that makes sharding work, one key on one node. Write the hot key to *every* cache shard rather than the single one its hash picks, and have the application choose a shard at random on each read. Three million reads across eight shards is 375,000 apiece. The key now exists in eight places, so every change has to reach all eight before they agree again.
- **Local cache** — hold the very hottest keys in an in-process cache, taking that load off the external cache entirely.
- **Rate limiting** — throttle abusive traffic aimed at specific keys.

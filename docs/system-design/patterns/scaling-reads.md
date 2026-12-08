---
sidebar_position: 4
title: The same answer, a million times
sidebar_label: "Scaling reads: The same answer, a million times"
hide_table_of_contents: true
---

# The same answer, a million times

<Updated date="2026-11-20" />

<Topics tags={['Read:write ratio', 'Denormalisation', 'Read replicas', 'Replication lag', 'Cache layers & CDN']} />

At 08:12 the city's busiest metro line closes, every train on it held where it stands. Over the next ten minutes three million people open the transit app, and all of them see the same closure notice. None of them write anything. One row, written once, gets read three million times.

That shape of load is what **read-heavy** means: enormous demand for data almost nobody is changing.

:::note What the ratio looks like in the wild

- **~60:1** — Twitter timelines (2012): 300K+ timeline queries/sec against ~5K tweets/sec
- **~500:1** — Facebook's social graph (TAO, 2013): 99.8% of API calls were reads, 0.2% writes
- **~2,000:1** — English Wikipedia: 4,500+ page views/sec against 2+ edits/sec

:::

No single read here is hard. The problem is volume, and volume is two numbers multiplied: **how many reads reach the database**, and **how much work each one costs it**.

Every technique below moves one of those two numbers, or both:

- **Shrink** the work
- **Copy** the answer
- **Split** the data

Reach for them in that order, because it's also the order of what they cost you. The first costs a little on every write. The second costs freshness.<Sidenote>How recently what you're reading was true. A copy is always a snapshot of some earlier moment, and the only question is how much earlier.</Sidenote> The third rearranges your data layer permanently, which is why it comes last even though it's the one people reach for first.

<figure className="diagram" id="read-path-diagram">
<svg viewBox="0 0 700 252" width="700" height="252" role="img" aria-label="A read request travelling left to right from the client through a CDN, an application server, a cache, and finally the database, with the database optionally split into three shards below it. Two numbered markers labelled copy the answer sit on the CDN and the cache. One marker labelled shrink the work sits on the database. A third marker labelled split the data sits on the row of shards.">
  <defs>
    <marker id="sr-path-arrow" markerWidth="9" markerHeight="9" refX="6" refY="3" orient="auto" markerUnits="userSpaceOnUse"><path d="M0,0 L7,3 L0,6 Z" className="d-accent" /></marker>
  </defs>
  <text className="d-label" x="350" y="30" fontSize="11.5" textAnchor="middle">a read travels right until something can answer it</text>
  <rect className="d-fill" x="20" y="52" width="76" height="44" rx="6" />
  <rect className="d-stroke" x="20" y="52" width="76" height="44" rx="6" strokeWidth="1.5" />
  <text className="d-text" x="58" y="79" fontSize="11.5" textAnchor="middle">Client</text>
  <rect className="d-fill" x="130" y="52" width="80" height="44" rx="6" />
  <rect className="d-stroke" x="130" y="52" width="80" height="44" rx="6" strokeWidth="1.5" />
  <text className="d-text" x="170" y="79" fontSize="11.5" textAnchor="middle">CDN</text>
  <rect className="d-fill" x="244" y="52" width="100" height="44" rx="6" />
  <rect className="d-stroke" x="244" y="52" width="100" height="44" rx="6" strokeWidth="1.5" />
  <text className="d-text" x="294" y="79" fontSize="11.5" textAnchor="middle">App server</text>
  <rect className="d-fill" x="378" y="52" width="86" height="44" rx="6" />
  <rect className="d-stroke" x="378" y="52" width="86" height="44" rx="6" strokeWidth="1.5" />
  <text className="d-text" x="421" y="79" fontSize="11.5" textAnchor="middle">Cache</text>
  <rect className="d-fill" x="498" y="52" width="140" height="44" rx="6" />
  <rect className="d-stroke" x="498" y="52" width="140" height="44" rx="6" strokeWidth="1.5" />
  <text className="d-text" x="568" y="79" fontSize="11.5" textAnchor="middle">Database</text>
  <line className="d-accent-stroke" x1="96" y1="74" x2="126" y2="74" strokeWidth="1.5" markerEnd="url(#sr-path-arrow)" />
  <line className="d-accent-stroke" x1="210" y1="74" x2="240" y2="74" strokeWidth="1.5" markerEnd="url(#sr-path-arrow)" />
  <line className="d-accent-stroke" x1="344" y1="74" x2="374" y2="74" strokeWidth="1.5" markerEnd="url(#sr-path-arrow)" />
  <line className="d-accent-stroke" x1="464" y1="74" x2="494" y2="74" strokeWidth="1.5" markerEnd="url(#sr-path-arrow)" />
  <line className="d-accent-stroke" x1="568" y1="98" x2="568" y2="140" strokeWidth="1.5" strokeDasharray="4 4" markerEnd="url(#sr-path-arrow)" />
  <rect className="d-fill" x="457" y="150" width="66" height="38" rx="5" />
  <rect className="d-stroke" x="457" y="150" width="66" height="38" rx="5" strokeWidth="1.5" />
  <text className="d-text" x="490" y="174" fontSize="10.5" textAnchor="middle">Shard 1</text>
  <rect className="d-fill" x="535" y="150" width="66" height="38" rx="5" />
  <rect className="d-stroke" x="535" y="150" width="66" height="38" rx="5" strokeWidth="1.5" />
  <text className="d-text" x="568" y="174" fontSize="10.5" textAnchor="middle">Shard 2</text>
  <rect className="d-fill" x="613" y="150" width="66" height="38" rx="5" />
  <rect className="d-stroke" x="613" y="150" width="66" height="38" rx="5" strokeWidth="1.5" />
  <text className="d-text" x="646" y="174" fontSize="10.5" textAnchor="middle">Shard 3</text>
  <text className="d-text" x="568" y="206" fontSize="10.5" textAnchor="middle">only when one machine can't hold it all</text>
  <circle cx="134" cy="48" r="10" fill="var(--ifm-background-color)" />
  <circle className="d-accent-stroke" cx="134" cy="48" r="10" strokeWidth="1.5" />
  <text className="d-label" x="134" y="52" fontSize="11.5" fontWeight="600" textAnchor="middle">2</text>
  <circle cx="382" cy="48" r="10" fill="var(--ifm-background-color)" />
  <circle className="d-accent-stroke" cx="382" cy="48" r="10" strokeWidth="1.5" />
  <text className="d-label" x="382" y="52" fontSize="11.5" fontWeight="600" textAnchor="middle">2</text>
  <circle cx="502" cy="48" r="10" fill="var(--ifm-background-color)" />
  <circle className="d-accent-stroke" cx="502" cy="48" r="10" strokeWidth="1.5" />
  <text className="d-label" x="502" y="52" fontSize="11.5" fontWeight="600" textAnchor="middle">1</text>
  <circle cx="461" cy="146" r="10" fill="var(--ifm-background-color)" />
  <circle className="d-accent-stroke" cx="461" cy="146" r="10" strokeWidth="1.5" />
  <text className="d-label" x="461" y="150" fontSize="11.5" fontWeight="600" textAnchor="middle">3</text>
  <circle cx="130" cy="230" r="9" fill="var(--ifm-background-color)" />
  <circle className="d-accent-stroke" cx="130" cy="230" r="9" strokeWidth="1.5" />
  <text className="d-label" x="130" y="234" fontSize="11" fontWeight="600" textAnchor="middle">1</text>
  <text className="d-text" x="144" y="234" fontSize="11.5" textAnchor="start">shrink the work</text>
  <circle cx="300" cy="230" r="9" fill="var(--ifm-background-color)" />
  <circle className="d-accent-stroke" cx="300" cy="230" r="9" strokeWidth="1.5" />
  <text className="d-label" x="300" y="234" fontSize="11" fontWeight="600" textAnchor="middle">2</text>
  <text className="d-text" x="314" y="234" fontSize="11.5" textAnchor="start">copy the answer</text>
  <circle cx="470" cy="230" r="9" fill="var(--ifm-background-color)" />
  <circle className="d-accent-stroke" cx="470" cy="230" r="9" strokeWidth="1.5" />
  <text className="d-label" x="470" y="234" fontSize="11" fontWeight="600" textAnchor="middle">3</text>
  <text className="d-text" x="484" y="234" fontSize="11.5" textAnchor="start">split the data</text>
</svg>
<figcaption>The earlier a read can be answered, the less work reaches the database. The badges mark where each of the three moves acts on that path.</figcaption>
</figure>

## ① Shrink the work

All three million reads still arrive here, and the database still answers every one of them. These techniques only make each answer cheaper to produce.

### Index what you filter on

An **index** is a lookup structure the database maintains beside a table so it can jump straight to the rows matching a condition instead of inspecting every row. [Finding the needle](../building-blocks/finding-the-needle) covers the kinds and how to choose between them.

What matters for volume is how an index changes the *shape* of the cost. Without one, a query's work grows with the table: ten times the rows, ten times the reading. With one, it grows with the depth of a tree, and a tree deep enough to index a million rows is only a couple of levels deeper for a billion. The table grows and the read barely notices. Indexing comes first because it's the only move here that costs you almost nothing.

### Denormalise what's read most

Indexing makes *finding* rows cheap. **Assembling** them is a separate cost, and no index touches it.

A departure board needs three facts per train: a time, a line and a destination. [Normalisation](../building-blocks/where-data-lives#shape-normalization-vs-denormalization) keeps each of those in exactly one table, so the board has to put them back together on every request:

```sql
SELECT d.depart_at, m.name AS line, s.name AS towards
FROM   departures d                        -- every train calling at a stop
JOIN   metro_lines m ON m.id = d.line_id   -- ...which line it runs on
JOIN   stops s ON s.id = d.destination_id  -- ...where it's heading
WHERE  d.stop_id = 4417                    -- the stop we're drawing
  AND  d.depart_at > now()
ORDER  BY d.depart_at
LIMIT  12;
```

The filter and the sort earn their cost; twelve upcoming departures is what was asked for. The joins don't. Twelve rows with two names apiece means twenty-four extra lookups into two other tables, and across three million boards that comes to **seventy-two million lookups in ten minutes**, every one of them fetching a name that hasn't changed in years.

**Denormalise** the board: copy the two names into the departure row and leave them there. The joins go away.

```sql
SELECT depart_at, line_name, towards      -- read straight off the row
FROM   departures
WHERE  stop_id = 4417
  AND  depart_at > now()
ORDER  BY depart_at
LIMIT  12;
```

Same table, same filter, same twelve rows coming back. **The seventy-two million lookups are gone.**

That work **moved** rather than disappeared, from read time to write time. "Central" now sits in thousands of departure rows, so renaming a station becomes thousands of writes, and until the last one lands two boards disagree.

The ratio decides this one. At a thousand reads per write, paying a thousandfold penalty on the rare write to make the common read trivial is an easy trade. Invert the ratio and the same design wrecks you. Denormalise the read path that is genuinely hot and leave the rest normalised.

## ② Copy the answer

Cheaper reads still run through one machine, with one set of disks and one network card. When that server is answering as fast as it physically can and the queue is still growing, stop making reads cheaper and start adding places that can answer them.

### Read replicas

Turn the one database into a group. The **leader** accepts every write. The **followers** hold copies of the same data and serve nothing but reads.<Sidenote>Databases differ on what they call these: primary and standby, writer and reader, leader and follower. Same structure underneath.</Sidenote> Point read traffic at the followers and read capacity becomes something you can buy: add a follower, get more reads. The write path never changes.

<figure className="diagram">
<svg viewBox="0 0 700 288" width="700" height="288" role="img" aria-label="A leader database with three followers. All writes go to the leader. Reads are spread across the three followers. A replication path runs from the leader to each follower, labelled as either asynchronous or synchronous. Every follower holds a complete copy of the data.">
  <defs>
    <marker id="sr-repl-arrow" markerWidth="9" markerHeight="9" refX="6" refY="3" orient="auto" markerUnits="userSpaceOnUse"><path d="M0,0 L7,3 L0,6 Z" className="d-accent" /></marker>
  </defs>
  <rect className="d-fill" x="250" y="28" width="190" height="50" rx="6" />
  <rect className="d-accent-stroke" x="250" y="28" width="190" height="50" rx="6" strokeWidth="2" />
  <text className="d-text" x="345" y="48" fontSize="12" textAnchor="middle">Leader</text>
  <text className="d-text" x="345" y="65" fontSize="10.5" textAnchor="middle">takes every write</text>
  <rect className="d-fill" x="250" y="112" width="190" height="42" rx="6" />
  <rect className="d-stroke" x="250" y="112" width="190" height="42" rx="6" strokeWidth="1.5" />
  <text className="d-text" x="345" y="137" fontSize="11.5" textAnchor="middle">Follower</text>
  <rect className="d-fill" x="250" y="166" width="190" height="42" rx="6" />
  <rect className="d-stroke" x="250" y="166" width="190" height="42" rx="6" strokeWidth="1.5" />
  <text className="d-text" x="345" y="191" fontSize="11.5" textAnchor="middle">Follower</text>
  <rect className="d-fill" x="250" y="220" width="190" height="42" rx="6" />
  <rect className="d-stroke" x="250" y="220" width="190" height="42" rx="6" strokeWidth="1.5" />
  <text className="d-text" x="345" y="245" fontSize="11.5" textAnchor="middle">Follower</text>
  <text className="d-text" x="150" y="57" fontSize="12" textAnchor="end">writes</text>
  <line className="d-accent-stroke" x1="158" y1="53" x2="246" y2="53" strokeWidth="1.5" markerEnd="url(#sr-repl-arrow)" />
  <text className="d-text" x="150" y="191" fontSize="12" textAnchor="end">reads</text>
  <line className="d-accent-stroke" x1="158" y1="133" x2="246" y2="133" strokeWidth="1.5" markerEnd="url(#sr-repl-arrow)" />
  <line className="d-accent-stroke" x1="158" y1="187" x2="246" y2="187" strokeWidth="1.5" markerEnd="url(#sr-repl-arrow)" />
  <line className="d-accent-stroke" x1="158" y1="241" x2="246" y2="241" strokeWidth="1.5" markerEnd="url(#sr-repl-arrow)" />
  <path className="d-stroke" d="M440,53 H500 V241" strokeWidth="1.5" strokeDasharray="4 4" />
  <line className="d-stroke" x1="500" y1="133" x2="446" y2="133" strokeWidth="1.5" strokeDasharray="4 4" markerEnd="url(#sr-repl-arrow)" />
  <line className="d-stroke" x1="500" y1="187" x2="446" y2="187" strokeWidth="1.5" strokeDasharray="4 4" markerEnd="url(#sr-repl-arrow)" />
  <line className="d-stroke" x1="500" y1="241" x2="446" y2="241" strokeWidth="1.5" strokeDasharray="4 4" markerEnd="url(#sr-repl-arrow)" />
  <text className="d-text" x="512" y="100" fontSize="11.5" textAnchor="start">replication</text>
  <text className="d-text" x="512" y="116" fontSize="10.5" textAnchor="start">(async or sync)</text>
  <text className="d-text" x="345" y="281" fontSize="10.5" textAnchor="middle">every follower holds a complete copy of the data</text>
</svg>
<figcaption>Writes converge on one machine; reads fan out across many. The dashed arrows matter just as much: every problem here comes down to how long a change takes to reach a follower.</figcaption>
</figure>

The leader keeps followers current by shipping its changes to them. That's **replication**, and *when* it happens is the decision that matters:

- **Asynchronous.** The leader commits, answers the client, then sends the change to followers. Writes stay fast because they never wait for anybody. The followers trail the leader by a window called **replication lag**, usually milliseconds and occasionally far worse under load, and a read served inside that window returns a value the leader has already replaced.
- **Synchronous.** The leader waits for followers to confirm before committing. No follower can serve a stale read, and every write pays for the slowest follower's round trip. A follower that is merely *slow* rather than dead will stall writes entirely.

That's the [consistency-versus-latency trade](../building-blocks/cap-theorem) in its most concrete form. Most systems pick async deliberately: show a departure board that's a few milliseconds old, keep writes quick. For the read that genuinely must not be stale, send that one to the leader instead, and spend the replica and cache budget on the reads that don't care.

Replication also buys **failover**: if the leader dies, a follower gets promoted and takes over writes. Under async replication the promoted follower only has what reached it, so writes the old leader had already acknowledged but not yet shipped are gone. You buy availability with a small window of durability.

One limit decides whether replicas are an option at all: **a follower is a complete copy.** Every one of them holds the entire dataset. Replicas multiply read capacity and do nothing for data volume or write throughput, so they work only while all your data still fits on one machine. Once it doesn't, you need the third move.

### Cache the finished answer

*Both ② boxes in the [read path diagram](#read-path-diagram): the CDN and the cache.*

A follower still has to *run the query*. A cache doesn't: it stores the finished answer under a key and hands it straight back. [Caching](../building-blocks/caching) covers it in full: where caches live, how reads and writes flow through them, how a copy is kept current, what gets evicted, and what breaks under load once a single key gets hot. For read scaling the point is narrower. A cache is the only tool on this page that takes a read to **zero database work**, not merely to a cheaper query.

It does that at two different distances. An **application-layer cache** such as Redis sits beside your servers and absorbs reads before they reach the database. A **CDN** does the same job geographically, holding the answer in a city near the reader so the request never crosses a continent.

You gain load the database never sees, and latency that drops because the answer was computed in advance. You pay for it twice. **Operational overhead**: a copy has to be kept current, and deciding when to discard it is genuinely hard. **Eventual consistency**: between the data changing and the copy catching up there's a gap, and inside it you serve something untrue with full confidence.

## ③ Split the data

**Sharding** cuts the dataset into slices that live on separate machines, so each machine holds a fraction of the rows and answers reads for its own slice. It does scale reads, and it arrives with a bill: a shard map to route every key, fan-out-and-merge for any query that doesn't filter on the shard key, and a rebalance every time you add or remove a shard. [Splitting the data](../building-blocks/splitting-the-data) covers all of it.

For *reads specifically*, reach for sharding last. Replicas and caches are **additive**: bolt one on, take it off again, and your tables, queries and data model are untouched. Sharding is **structural**. It changes where every row lives and which queries are cheap, and you can't quietly undo it next quarter. That's too much machinery for a problem that is only about reads.

Sharding earns its place for the two things replicas and caches cannot do: hold data that no longer fits on one machine, and absorb **write** volume. Both are the next lesson's subject.

## The order you reach for them

| Move | Tool | What it buys | What it costs |
| --- | --- | --- | --- |
| **Shrink** | Index the filtered columns | Read cost stops tracking table size | A little write and storage overhead |
| **Shrink** | Denormalise the hot path | The join disappears from the read | Writes fan out; one fact in many rows can disagree with itself |
| **Copy** | Read replicas | Read capacity you can keep adding to | Replication lag, or slower writes if you make it synchronous |
| **Copy** | Cache or CDN | Reads that never reach the database at all | Staleness, and invalidation to get right |
| **Split** | Shard | Data and writes beyond one machine | A permanent change to the data layer |

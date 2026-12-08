---
sidebar_position: 5
title: Where data lives
sidebar_label: "Databases: Where data lives"
hide_table_of_contents: true
---

# Where data lives

<Updated date="2026-10-10" />

<Topics tags={['ACID', 'Normalization', 'Relational / SQL', 'Document DBs', 'Key-value stores', 'Wide-column DBs', 'Graph DBs']} />

Once a request reaches a server, it almost always needs to read or write data — and "the database" is not one thing. Before picking one you answer three questions in order: what guarantees do you need when data changes (ACID), how should the data be shaped (normalized or not), and which family of store fits the way you'll actually read and write it. The last question is really a choice of trade-offs, which is why there are so many kinds.

## The guarantees: ACID

**ACID** is the set of promises a transaction makes — a transaction being a group of statements that should be treated as one unit of work.

- **Atomicity** — the whole transaction either succeeds completely or fails completely. If any statement in it fails, the entire transaction fails and the database is left unchanged, as if nothing happened.
- **Consistency** — a transaction can only move the database from one valid state to another, never leaving it in a state that breaks its rules or validations.
- **Isolation** — concurrent transactions shouldn't corrupt each other. Full isolation is expensive, though, so databases offer a ladder of **isolation levels** — each step up rules out one more way transactions can interfere, in exchange for some concurrency. From weakest to strongest:
    - **Read uncommitted** — a transaction can read another's uncommitted writes, which allows a **dirty read**: you act on a value that may later be rolled back and never truly existed.
    - **Read committed** — you only see committed data, so no dirty reads — but a **non-repeatable read** remains: read the same row twice and it can differ, because another transaction committed a change in between.
    - **Repeatable read** — a row you've already read won't change if you read it again,<Sidenote>How does the database hold that row steady? Two different tactics, depending on the engine. With **locking**, your transaction keeps a lock on every row it reads until it commits, so no one else is allowed to change those rows while you're still working. With **MVCC** (multi-version concurrency control — PostgreSQL, MySQL's InnoDB, Oracle), nothing is locked: your transaction reads from a snapshot of the data frozen at the moment it began, so other transactions can update the row freely and you simply keep seeing the older version. Same guarantee, opposite approach — one stops others from writing, the other just hides their writes from you. MVCC is the common default today. One wrinkle: because a snapshot also hides *newly inserted* rows, MVCC engines like these often prevent the phantom described below as well — which is why the textbook ladder and real databases don't line up exactly.</Sidenote> yet **phantom reads** still slip through. The guarantee protects rows that *already exist* — not the *set* of rows a condition matches. Run `SELECT … WHERE age > 30`, and while you work, another transaction can insert a new row that also matches and commit it, so re-running the exact same query returns an extra row that was never there before — a phantom.
    - **Serializable** — the strictest level: the outcome is guaranteed to match *some* order of running the transactions one at a time. No anomalies — and the most contention, so the slowest.
- **Durability** — once a transaction is committed, it stays committed, even through a crash or power loss, because the result is written to non-volatile storage.

## Shape: normalization vs denormalization

**Normalization** means keeping each piece of information in exactly one place. **Denormalization** means deliberately copying it to more than one place.

Picture a departure board — the next few trains leaving a stop, each with a time, a line and a destination. Normalized, those three facts live in three tables: the time in `departures`, the line's name in `metro_lines`, the station's name in `stops`. A departure row doesn't hold the names at all, only ids pointing at the rows that do. "Central" is written down once, however many trains run on that line.

<figure className="diagram" id="normalization-diagram">
<svg viewBox="0 0 700 358" width="700" height="358" role="img" aria-label="Two designs side by side. On the left, the normalized design: a board query reads the departures table, which holds only ids for the line and the destination, so the read follows those ids on to two further tables, metro_lines and stops. One read touches three tables. On the right, the denormalized design: the departures table carries the line name and destination name as columns of its own, so the same board query touches only that one table. The two copied columns are outlined, and the name Central repeats in every departure row on that line. The metro_lines and stops tables still exist but are faded, untouched by the read.">
  <defs>
    <marker id="wdl-shape-arrow" markerWidth="9" markerHeight="9" refX="6" refY="3" orient="auto" markerUnits="userSpaceOnUse"><path d="M0,0 L7,3 L0,6 Z" className="d-accent" /></marker>
  </defs>
  <line className="d-stroke" x1="350" y1="34" x2="350" y2="348" strokeWidth="1" strokeDasharray="3 4" />

  <text className="d-label" x="176" y="22" fontSize="12.5" fontWeight="600" textAnchor="middle">Normalized</text>
  <text className="d-text" x="176" y="38" fontSize="10" textAnchor="middle">one fact, one place</text>
  <rect className="d-fill" x="106" y="52" width="140" height="28" rx="5" />
  <rect className="d-stroke" x="106" y="52" width="140" height="28" rx="5" strokeWidth="1.5" />
  <text className="d-text" x="176" y="70" fontSize="10.5" textAnchor="middle">board query</text>
  <line className="d-accent-stroke" x1="176" y1="82" x2="176" y2="112" strokeWidth="1.5" markerEnd="url(#wdl-shape-arrow)" />

  <text className="d-label" x="30" y="128" fontSize="10">departures</text>
  <rect className="d-fill" x="30" y="134" width="292" height="74" rx="4" />
  <rect className="d-stroke" x="30" y="134" width="292" height="74" rx="4" strokeWidth="1.5" />
  <line className="d-stroke" x1="30" y1="154" x2="322" y2="154" strokeWidth="1" />
  <line className="d-stroke" x1="127" y1="134" x2="127" y2="208" strokeWidth="0.75" />
  <line className="d-stroke" x1="224" y1="134" x2="224" y2="208" strokeWidth="0.75" />
  <text className="d-text" x="78" y="148" fontSize="9" textAnchor="middle">depart_at</text>
  <text className="d-text" x="175" y="148" fontSize="9" textAnchor="middle">line_id</text>
  <text className="d-text" x="273" y="148" fontSize="9" textAnchor="middle">dest_id</text>
  <text className="d-label" x="78" y="167" fontSize="9.5" textAnchor="middle">08:14</text>
  <text className="d-label" x="175" y="167" fontSize="9.5" textAnchor="middle">7</text>
  <text className="d-label" x="273" y="167" fontSize="9.5" textAnchor="middle">31</text>
  <text className="d-label" x="78" y="185" fontSize="9.5" textAnchor="middle">08:17</text>
  <text className="d-label" x="175" y="185" fontSize="9.5" textAnchor="middle">7</text>
  <text className="d-label" x="273" y="185" fontSize="9.5" textAnchor="middle">44</text>
  <text className="d-label" x="78" y="203" fontSize="9.5" textAnchor="middle">08:21</text>
  <text className="d-label" x="175" y="203" fontSize="9.5" textAnchor="middle">7</text>
  <text className="d-label" x="273" y="203" fontSize="9.5" textAnchor="middle">31</text>

  <line className="d-accent-stroke" x1="175" y1="210" x2="107" y2="241" strokeWidth="1.5" markerEnd="url(#wdl-shape-arrow)" />
  <line className="d-accent-stroke" x1="273" y1="210" x2="256" y2="241" strokeWidth="1.5" markerEnd="url(#wdl-shape-arrow)" />

  <text className="d-label" x="30" y="240" fontSize="10">metro_lines</text>
  <rect className="d-fill" x="30" y="246" width="138" height="56" rx="4" />
  <rect className="d-stroke" x="30" y="246" width="138" height="56" rx="4" strokeWidth="1.5" />
  <line className="d-stroke" x1="30" y1="266" x2="168" y2="266" strokeWidth="1" />
  <line className="d-stroke" x1="64" y1="246" x2="64" y2="302" strokeWidth="0.75" />
  <text className="d-text" x="47" y="260" fontSize="9" textAnchor="middle">id</text>
  <text className="d-text" x="116" y="260" fontSize="9" textAnchor="middle">name</text>
  <text className="d-label" x="47" y="279" fontSize="9.5" textAnchor="middle">7</text>
  <text className="d-label" x="116" y="279" fontSize="9.5" textAnchor="middle">Central</text>
  <text className="d-label" x="47" y="297" fontSize="9.5" textAnchor="middle">9</text>
  <text className="d-label" x="116" y="297" fontSize="9.5" textAnchor="middle">Harbour</text>

  <text className="d-label" x="184" y="240" fontSize="10">stops</text>
  <rect className="d-fill" x="184" y="246" width="138" height="56" rx="4" />
  <rect className="d-stroke" x="184" y="246" width="138" height="56" rx="4" strokeWidth="1.5" />
  <line className="d-stroke" x1="184" y1="266" x2="322" y2="266" strokeWidth="1" />
  <line className="d-stroke" x1="218" y1="246" x2="218" y2="302" strokeWidth="0.75" />
  <text className="d-text" x="201" y="260" fontSize="9" textAnchor="middle">id</text>
  <text className="d-text" x="270" y="260" fontSize="9" textAnchor="middle">name</text>
  <text className="d-label" x="201" y="279" fontSize="9.5" textAnchor="middle">31</text>
  <text className="d-label" x="270" y="279" fontSize="9.5" textAnchor="middle">Northgate</text>
  <text className="d-label" x="201" y="297" fontSize="9.5" textAnchor="middle">44</text>
  <text className="d-label" x="270" y="297" fontSize="9.5" textAnchor="middle">Eastfield</text>

  <text className="d-text" x="176" y="340" fontSize="11" textAnchor="middle">one read touches 3 tables</text>

  <text className="d-label" x="524" y="22" fontSize="12.5" fontWeight="600" textAnchor="middle">Denormalized</text>
  <text className="d-text" x="524" y="38" fontSize="10" textAnchor="middle">the two names copied in</text>
  <rect className="d-fill" x="454" y="52" width="140" height="28" rx="5" />
  <rect className="d-stroke" x="454" y="52" width="140" height="28" rx="5" strokeWidth="1.5" />
  <text className="d-text" x="524" y="70" fontSize="10.5" textAnchor="middle">board query</text>
  <line className="d-accent-stroke" x1="524" y1="82" x2="524" y2="130" strokeWidth="1.5" markerEnd="url(#wdl-shape-arrow)" />

  <text className="d-label" x="378" y="128" fontSize="10">departures</text>
  <rect className="d-fill" x="378" y="134" width="292" height="74" rx="4" />
  <rect className="d-stroke" x="378" y="134" width="292" height="74" rx="4" strokeWidth="1.5" />
  <line className="d-stroke" x1="378" y1="154" x2="670" y2="154" strokeWidth="1" />
  <line className="d-stroke" x1="475" y1="134" x2="475" y2="208" strokeWidth="0.75" />
  <line className="d-stroke" x1="572" y1="134" x2="572" y2="208" strokeWidth="0.75" />
  <text className="d-text" x="426" y="148" fontSize="9" textAnchor="middle">depart_at</text>
  <text className="d-text" x="523" y="148" fontSize="9" textAnchor="middle">line_name</text>
  <text className="d-text" x="621" y="148" fontSize="9" textAnchor="middle">towards</text>
  <text className="d-label" x="426" y="167" fontSize="9.5" textAnchor="middle">08:14</text>
  <text className="d-label" x="426" y="185" fontSize="9.5" textAnchor="middle">08:17</text>
  <text className="d-label" x="426" y="203" fontSize="9.5" textAnchor="middle">08:21</text>
  <text className="d-accent" stroke="none" x="523" y="167" fontSize="9.5" textAnchor="middle" fontFamily="var(--font-mono)">Central</text>
  <text className="d-accent" stroke="none" x="523" y="185" fontSize="9.5" textAnchor="middle" fontFamily="var(--font-mono)">Central</text>
  <text className="d-accent" stroke="none" x="523" y="203" fontSize="9.5" textAnchor="middle" fontFamily="var(--font-mono)">Central</text>
  <text className="d-accent" stroke="none" x="621" y="167" fontSize="9.5" textAnchor="middle" fontFamily="var(--font-mono)">Northgate</text>
  <text className="d-label" x="621" y="185" fontSize="9.5" textAnchor="middle">Eastfield</text>
  <text className="d-accent" stroke="none" x="621" y="203" fontSize="9.5" textAnchor="middle" fontFamily="var(--font-mono)">Northgate</text>
  <rect className="d-accent-stroke" x="475" y="134" width="195" height="74" strokeWidth="1.5" />

  <text className="d-accent" stroke="none" x="524" y="228" fontSize="10" textAnchor="middle">the same name, written into every row</text>

  <g opacity="0.38">
    <text className="d-label" x="378" y="252" fontSize="10">metro_lines</text>
    <rect className="d-fill" x="378" y="258" width="138" height="38" rx="4" />
    <rect className="d-stroke" x="378" y="258" width="138" height="38" rx="4" strokeWidth="1.5" />
    <line className="d-stroke" x1="378" y1="278" x2="516" y2="278" strokeWidth="1" />
    <line className="d-stroke" x1="412" y1="258" x2="412" y2="296" strokeWidth="0.75" />
    <text className="d-text" x="395" y="272" fontSize="9" textAnchor="middle">id</text>
    <text className="d-text" x="464" y="272" fontSize="9" textAnchor="middle">name</text>
    <text className="d-label" x="395" y="291" fontSize="9.5" textAnchor="middle">7</text>
    <text className="d-label" x="464" y="291" fontSize="9.5" textAnchor="middle">Central</text>
    <text className="d-label" x="532" y="252" fontSize="10">stops</text>
    <rect className="d-fill" x="532" y="258" width="138" height="38" rx="4" />
    <rect className="d-stroke" x="532" y="258" width="138" height="38" rx="4" strokeWidth="1.5" />
    <line className="d-stroke" x1="532" y1="278" x2="670" y2="278" strokeWidth="1" />
    <line className="d-stroke" x1="566" y1="258" x2="566" y2="296" strokeWidth="0.75" />
    <text className="d-text" x="549" y="272" fontSize="9" textAnchor="middle">id</text>
    <text className="d-text" x="618" y="272" fontSize="9" textAnchor="middle">name</text>
    <text className="d-label" x="549" y="291" fontSize="9.5" textAnchor="middle">31</text>
    <text className="d-label" x="618" y="291" fontSize="9.5" textAnchor="middle">Northgate</text>
  </g>
  <text className="d-text" x="524" y="312" fontSize="9.5" textAnchor="middle">a rename is still written here</text>
  <text className="d-text" x="524" y="340" fontSize="11" textAnchor="middle">one read touches 1 table</text>
</svg>
<figcaption>The same board, two shapes. Normalized, each name is written down once and the read goes and fetches it. Denormalized, the names are copied into every departure row — the read gets shorter, and the same fact now exists in thousands of places that can fall out of step.</figcaption>
</figure>

Denormalize and the names move into the departure row itself. The read gets shorter — one table instead of three — but "Central" is now written into every departure on that line.

That's the trade, and it is between clean writes and cheap reads. Renaming a station is one update to one row while the name lives in one place. Once it's copied across thousands of departure rows, the same rename becomes thousands of writes — and until the last one lands, two readers can see two different names for the same station. Normalize for correctness and simple writes; denormalize to make a hot read path faster, knowing you're taking on duplicated data that can disagree with itself.

## The families of store

Each family is tuned for a different access pattern. The question is never "which is best" but "which matches how this data is read and written."

| Family | Stores data as | Reach for it when | Example |
| --- | --- | --- | --- |
| **Relational (SQL)** | Tables and rows, with relationships | You have structured, related data that needs ACID guarantees and complex joins | PostgreSQL, MySQL |
| **Document** | JSON documents, flexible schema | The schema changes often, the data is deeply nested, or it's too irregular to fit a fixed schema | MongoDB |
| **Key-value** | A value looked up by a key | You need pure fast lookups with no queries or joins — often as a cache for hot or pre-computed values sitting in front of a durable store; it's fast but weak on consistency | Redis, DynamoDB |
| **Wide-column** | Columns, optimised for appends | Writes dominate: time-series data, event logs, IoT streams, append-and-aggregate analytics | Cassandra |
| **Graph** | Nodes and edges | Rarely — it's built for traversing relationships, but even large social networks model those in SQL instead | Neo4j, Neptune |

:::tip In an interview
SQL handles complex joins well, but reaching for heavy, reporting-style queries tends to raise performance flags. Be ready to say whether the query is actually fast enough, or whether you'd serve it from a denormalized view, a cache, or pre-computed results instead.
:::

:::note The espresso-shot version
In case it isn't obvious: databases are an entire universe. Storage engines, indexing, query planning, concurrency control, replication, distributed consensus — every one of those is a field with its own thick textbooks (and its own tenured professors). Everything on this page is the two-minute summary. Pull on any single line here and a whole book falls out.
:::

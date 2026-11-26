# RabbitMQ: The Complete Guide

Every topic below has two parts:

- **In plain words**: a layman's explanation with an everyday analogy.
- **Technical explanation**: how it really works, with diagrams, tables and code.

> Diagrams use Mermaid. They render on GitHub, GitLab, VS Code (with a Mermaid extension), Obsidian, and most Markdown viewers.

## Table of contents

1. [What is RabbitMQ and why use it](#1-what-is-rabbitmq-and-why-use-it)
2. [Core architecture and message flow](#2-core-architecture-and-message-flow)
3. [Connections, channels and virtual hosts](#3-connections-channels-and-virtual-hosts)
4. [Exchanges](#4-exchanges)
5. [Bindings](#5-bindings)
6. [Queues](#6-queues)
7. [Anatomy of a message](#7-anatomy-of-a-message)
8. [Publishing: mandatory, alternate exchange, confirms](#8-publishing-mandatory-alternate-exchange-confirms)
9. [Consuming: acks, prefetch, ordering](#9-consuming-acks-prefetch-ordering)
10. [End-to-end reliability and delivery guarantees](#10-end-to-end-reliability-and-delivery-guarantees)
11. [Dead-lettering, TTL, retries and delayed messages](#11-dead-lettering-ttl-retries-and-delayed-messages)
12. [Messaging patterns](#12-messaging-patterns)
13. [Internals: Erlang, processes, storage, flow control](#13-internals-erlang-processes-storage-flow-control)
14. [Queue types: classic, quorum, stream](#14-queue-types-classic-quorum-stream)
15. [Clustering, high availability, federation, shovel](#15-clustering-high-availability-federation-shovel)
16. [Protocols and ports](#16-protocols-and-ports)
17. [Security](#17-security)
18. [Policies, monitoring and operations](#18-policies-monitoring-and-operations)
19. [Spring Boot integration](#19-spring-boot-integration)
20. [Performance tuning and best practices](#20-performance-tuning-and-best-practices)
21. [Common pitfalls](#21-common-pitfalls)
22. [RabbitMQ vs Kafka vs ActiveMQ](#22-rabbitmq-vs-kafka-vs-activemq)
23. [Interview questions and answers](#23-interview-questions-and-answers)
24. [Cheat sheet and glossary](#24-cheat-sheet-and-glossary)

---

## 1. What is RabbitMQ and why use it

### In plain words

Think of a busy restaurant. The waiter (producer) writes an order ticket and clips it on the kitchen rail. The chefs (consumers) pick tickets off the rail when they are free. The waiter doesn't stand there waiting for the food to be cooked, and the chef doesn't care which waiter wrote the ticket. If the kitchen is slow, tickets pile up on the rail instead of the waiters being stuck.

RabbitMQ is that rail, plus a very smart assistant that decides which rail each ticket goes on.

### Technical explanation

RabbitMQ is an open-source **message broker**, written in **Erlang**. Applications talk to it over network protocols (originally AMQP 0-9-1; today also AMQP 1.0, MQTT, STOMP and a dedicated stream protocol). Its job is to accept messages from **producers**, route them according to rules, store them safely, and deliver them to **consumers**.

```mermaid
flowchart LR
    subgraph Synchronous["Without a broker (synchronous)"]
        A1[Order service] -->|waits for reply| B1[Email service]
    end
    subgraph Asynchronous["With RabbitMQ (asynchronous)"]
        A2[Order service] --> Q[(RabbitMQ)]
        Q --> B2[Email service]
    end
```

**Why teams use a broker**

| Benefit | Meaning |
|---|---|
| Decoupling | Producer and consumer don't know about each other, only the message format |
| Asynchrony | The producer continues immediately instead of waiting for slow work |
| Load leveling | Traffic spikes pile up in a queue and are drained at the consumer's pace |
| Reliability | Messages survive consumer downtime (and, if configured, broker restarts) |
| Fan-out | One event can reach many independent consumers |
| Scalability | Add more consumers to a queue to process in parallel |

**Trade-offs:** an extra moving part to operate, eventual consistency (the work happens later), duplicates are possible so consumers must be idempotent, and debugging a flow across services is harder.

---

## 2. Core architecture and message flow

### In plain words

A post office. You drop a letter in the box (producer to **exchange**). The sorting machine reads the address and decides which mailbags (**queues**) it goes into, using routing rules (**bindings**). Postmen (**consumers**) collect from the bags. The sorting machine never keeps letters; the bags do.

### Technical explanation

```mermaid
flowchart LR
    P[Producer] -->|publish with routing key| E[Exchange]
    E -->|binding key matches| Q1[Queue A]
    E -->|binding key matches| Q2[Queue B]
    Q1 -->|deliver, wait for ack| C1[Consumer 1]
    Q2 -->|deliver, wait for ack| C2[Consumer 2]
```

| Term | What it is |
|---|---|
| Producer | App that publishes messages |
| Exchange | Receives messages and routes them. Stores nothing |
| Routing key | A string the producer attaches to a message, used by the exchange to route |
| Binding | A rule linking an exchange to a queue (with an optional binding key) |
| Queue | Buffer that stores messages until they are consumed |
| Consumer | App that receives messages from a queue |
| Broker | The RabbitMQ server (or cluster) |
| Virtual host (vhost) | A logical partition of the broker with its own exchanges, queues and permissions |

**Key rule:** a producer never publishes directly to a queue. It publishes to an exchange. (Publishing to the default exchange *looks* like publishing to a queue, see section 4.)

### Lifecycle of one message

```mermaid
sequenceDiagram
    participant P as Producer
    participant E as Exchange
    participant Q as Queue
    participant C as Consumer
    P->>E: 1. publish(message, routing key)
    E->>Q: 2. route using bindings
    Q-->>P: 3. publisher confirm (if enabled)
    Q->>C: 4. deliver message (unacked)
    C->>C: 5. process
    C->>Q: 6. ack
    Q->>Q: 7. delete message
```

1. The producer publishes to an exchange with a routing key.
2. The exchange evaluates its bindings and copies the message into every matching queue.
3. If publisher confirms are on, the broker confirms once the message is safely handled.
4. The broker pushes the message to a consumer. It is now **unacknowledged** but still held by the broker.
5. The consumer does its work.
6. The consumer sends an **ack**.
7. Only then does the broker delete the message. If the consumer dies before acking, the message is **redelivered**.

---

## 3. Connections, channels and virtual hosts

### In plain words

- A **connection** is a phone line between your app and the company switchboard. Setting one up is slow and costly.
- A **channel** is a separate conversation happening on that same phone line. Many conversations can share one line.
- A **virtual host** is a separate floor in the building. Each floor has its own rooms (queues), its own key cards (permissions), and people on one floor can't see the other.

### Technical explanation

```mermaid
flowchart TB
    App[Application] -->|1 TCP connection| Broker
    subgraph Broker["RabbitMQ broker"]
        subgraph V1["vhost: /orders"]
            E1[Exchanges] --- Q1[Queues]
        end
        subgraph V2["vhost: /billing"]
            E2[Exchanges] --- Q2[Queues]
        end
    end
    App -. channel 1 .-> V1
    App -. channel 2 .-> V1
    App -. channel 3 .-> V2
```

- **Connection:** one TCP (optionally TLS) connection. Expensive to open (handshake, auth), so open one per application (or a few), not one per message.
- **Channel:** a lightweight virtual connection multiplexed over a connection. Nearly all AMQP operations (publish, consume, declare) happen on a channel.
  - Rule of thumb: **one channel per thread**. Channels are generally not thread-safe to share.
  - A channel-level error (e.g. publishing to a missing exchange) closes only that channel, not the connection.
- **Virtual host:** a namespace. Exchanges, queues, bindings, policies and user permissions are all scoped to a vhost. Default vhost is `/`. Use vhosts to separate environments or teams on one broker.
- **Heartbeats:** periodic frames (default 60 s) that detect dead TCP connections.

---

## 4. Exchanges

### In plain words

The exchange is the **sorting machine**. It looks at the label on a letter (the routing key) and decides which bags to drop copies into. Different machines sort differently:

- **Direct:** only drop where the label matches exactly.
- **Fanout:** photocopy to every bag, ignore the label (a loudspeaker).
- **Topic:** match by pattern ("any letter about orders in Europe").
- **Headers:** look at stickers on the envelope instead of the address.

### Technical explanation

An exchange has a **type**, a name, and flags: `durable` (survives restart), `auto-delete` (removed when last binding is gone), `internal` (only reachable from other exchanges), and optional arguments such as `alternate-exchange`.

### 4.1 Direct exchange

Routes when the **routing key equals the binding key exactly**.

```mermaid
flowchart LR
    P[Producer] -->|"key = error"| E{{direct exchange}}
    E -->|"binding: error"| Q1[error_queue]
    E -->|"binding: info"| Q2[info_queue]
    E -->|"binding: error"| Q3[alert_queue]
```

A message with key `error` goes to `error_queue` and `alert_queue` (two queues share that binding key), not to `info_queue`.

### 4.2 Fanout exchange

Copies the message to **every bound queue**. The routing key is ignored.

```mermaid
flowchart LR
    P[Producer] --> E{{fanout exchange}}
    E --> Q1[email_queue]
    E --> Q2[sms_queue]
    E --> Q3[audit_queue]
```

Use for broadcasts: notifications, cache invalidation, logging to many sinks.

### 4.3 Topic exchange

Routing keys are dot-separated words (`order.eu.created`). Binding keys may contain wildcards:

| Wildcard | Meaning |
|---|---|
| `*` | exactly **one** word |
| `#` | **zero or more** words |

| Routing key | `order.*` | `order.#` | `#.created` | `*.eu.*` |
|---|---|---|---|---|
| `order.created` | yes | yes | yes | no |
| `order.eu.created` | no | yes | yes | yes |
| `order` | no | yes | no | no |
| `payment.created` | no | no | yes | no |

```mermaid
flowchart LR
    P[Producer] -->|"order.eu.created"| E{{topic exchange}}
    E -.->|"order.* (no match)"| Q1[queue 1]
    E ==>|"order.# (match)"| Q2[queue 2]
    E ==>|"#.created (match)"| Q3[queue 3]
```

### 4.4 Headers exchange

Ignores the routing key and matches on message **headers**. Binding argument `x-match` is `all` (every listed header must match) or `any` (at least one). Rarely used; topic exchanges cover most needs.

### 4.5 Default exchange

A built-in **direct** exchange with the empty name `""`. Every queue is automatically bound to it using **its own name** as the binding key. So publishing to `""` with routing key `my_queue` lands in `my_queue`. This is why tutorials appear to "publish to a queue".

### 4.6 Other useful exchange features

- **Exchange-to-exchange bindings:** chain exchanges to build routing topologies.
- **Alternate exchange:** catches messages the main exchange could not route (section 8).
- **Consistent-hash exchange (plugin):** spreads messages across N queues by hashing the routing key, used to shard load across queues.
- **Delayed-message exchange (plugin):** holds a message for a delay before routing (section 11).

### Choosing an exchange

| Need | Use |
|---|---|
| Send to one specific queue | default exchange or direct |
| Broadcast to everyone | fanout |
| Flexible pattern-based routing | topic |
| Route by metadata, not key | headers |
| Shard load across queues | consistent-hash plugin |

---

## 5. Bindings

### In plain words

A binding is a **sticky note on the sorting machine** saying "bag #3 wants letters labelled `order.*`". You (or your app) must write each sticky note yourself. Nothing is bound automatically, except that every bag has a note on the default machine with its own name.

### Technical explanation

A binding = **exchange + queue + binding key** (+ optional arguments). Created with `queue.bind`, which is idempotent (repeating it is harmless).

```mermaid
flowchart LR
    E{{orders.exchange}}
    E -- "order.*" --> QA[Queue A]
    E -- "payment.*" --> QA
    E -- "payment.*" --> QB[Queue B]
    X{{audit.exchange}} -- "#" --> QA
```

Facts:

- A queue can have **many bindings**: several keys on one exchange, and bindings to several exchanges.
- An exchange can have many bindings to many queues.
- If one message matches several bindings of the **same queue**, that queue gets **one copy**.
- If no binding matches, the message is dropped (unless `mandatory` or an alternate exchange is used).

**Ways to create bindings**

| Method | Example |
|---|---|
| Application code | `channel.queueBind("queueA", "orders.exchange", "order.*")` |
| Management UI | Exchanges, select exchange, Bindings, add queue and key |
| CLI | `rabbitmqadmin declare binding source=orders.exchange destination=queueA routing_key="order.*"` |
| Definitions file | JSON imported on broker start (infrastructure-as-code) |
| Spring AMQP | `BindingBuilder.bind(queue).to(exchange).with("order.*")` |

Typically the **consumer's** application declares its own queue and bindings at startup so the queue exists before messages arrive. Declarations are idempotent but must match existing properties, or the broker returns `PRECONDITION_FAILED`.

---

## 6. Queues

### In plain words

A queue is a **mailbag** or a waiting line. Letters are added at the back and handed out from the front. A letter stays in the bag until a postman says "got it, delivered". Some bags are permanent, some are temporary, some are private to one postman.

### Technical explanation

A queue stores messages in **FIFO** order until consumers acknowledge them.

**Declaration properties**

| Property | Meaning |
|---|---|
| `durable` | Queue definition survives broker restart |
| `exclusive` | Usable by one connection only; deleted when it closes |
| `auto-delete` | Deleted when its last consumer unsubscribes |
| `x-queue-type` | `classic`, `quorum` or `stream` |
| `x-message-ttl` | Per-queue message time-to-live |
| `x-expires` | Delete the queue itself after being unused this long |
| `x-max-length` / `x-max-length-bytes` | Cap on queue size |
| `x-overflow` | What to do at the cap: `drop-head` (default), `reject-publish`, `reject-publish-dlx` |
| `x-dead-letter-exchange` / `-routing-key` | Where rejected or expired messages go |
| `x-max-priority` | Enables priority (classic queues) |
| `x-single-active-consumer` | Only one consumer at a time receives messages (others stand by) |
| `x-delivery-limit` | Quorum queues: max redeliveries before dead-lettering |

**Queue states of a message:** `ready` (waiting for a consumer), `unacked` (delivered, waiting for ack). Queue depth in the UI = ready + unacked.

**Naming:** server-named queues (`amq.gen-...`) are handy for temporary, exclusive subscriptions.

---

## 7. Anatomy of a message

### In plain words

A message is a **parcel**: the contents (body) and a shipping label with extra information (properties and headers), such as "fragile" (persistent), "reply to this address", or "expires in 10 minutes".

### Technical explanation

```mermaid
flowchart TB
    M[Message]
    M --> B["Body: opaque bytes (JSON, Avro, protobuf...)"]
    M --> P[Properties]
    M --> H["Headers: custom key/value pairs"]
    P --> P1[delivery_mode: 1 transient, 2 persistent]
    P --> P2[content_type, content_encoding]
    P --> P3[correlation_id, reply_to]
    P --> P4[message_id, timestamp, type, app_id]
    P --> P5[expiration: per-message TTL]
    P --> P6[priority]
```

- The **body** is opaque to the broker. RabbitMQ never inspects it.
- **Routing key** is supplied at publish time (not stored as a property).
- Keep messages small (KBs, not MBs). Large payloads belong in object storage, with a reference in the message.
- Include a unique `message_id` so consumers can de-duplicate.

---

## 8. Publishing: mandatory, alternate exchange, confirms

### In plain words

Dropping a letter in the box doesn't prove it arrived. Three safeguards exist:

1. **Mandatory:** "if you can't sort this, hand it back to me."
2. **Alternate exchange:** "if you can't sort this, put it in the lost-and-found bag."
3. **Publisher confirm:** "send me a receipt once it's safely stored."

### Technical explanation

By default an **unroutable** message (no matching binding) is silently dropped.

```mermaid
flowchart TB
    P[Producer] --> E{{Exchange}}
    E -->|matches| Q[Queue]
    E -->|no match + mandatory| R["basic.return to producer"]
    E -->|no match + alternate exchange| AE{{Alternate exchange}}
    AE --> UQ[unroutable_queue]
    E -->|no match, neither set| D[(dropped silently)]
```

### Publisher confirms

```mermaid
sequenceDiagram
    participant P as Producer
    participant B as Broker
    P->>B: publish msg #1
    P->>B: publish msg #2
    B-->>P: ack (delivery tag 1)
    B-->>P: ack (delivery tag 2)
    Note over P,B: nack means the broker could not take responsibility
```

- Producer puts the channel in confirm mode (`confirm.select`). Each publish gets a sequence number.
- The broker sends `basic.ack` (or `basic.nack`) with that number.
- **When is the ack sent?** For unroutable messages: once the broker decides it is unroutable. For persistent messages on durable classic queues: after written to disk. For quorum queues: after a majority of replicas have it.
- Handle confirms **asynchronously** (callbacks) for throughput; confirming one message at a time is slow.
- AMQP transactions (`tx.select/commit`) exist but are far slower and rarely used.
- Confirms mean the **broker** took responsibility. They say nothing about whether a consumer processed the message.

---

## 9. Consuming: acks, prefetch, ordering

### In plain words

A postman takes a letter from the bag but the post office doesn't throw away its copy until the postman says "delivered." If the postman collapses on the way, the office hands the letter to someone else. **Prefetch** is how many letters a postman may carry at a time, so one slow postman doesn't hog the whole bag.

### Technical explanation

**Push vs pull**

- `basic.consume` (**push**, recommended): the broker pushes messages as they arrive.
- `basic.get` (**pull**): one message per call, polling. Inefficient; avoid for normal consumption.

**Acknowledgements**

| Method | Effect |
|---|---|
| `basic.ack` | Done, delete the message (can ack multiple up to a delivery tag) |
| `basic.nack` | Failed; choose `requeue=true` (back in queue) or `false` (dead-letter or discard). Supports multiple |
| `basic.reject` | Same as nack for a single message |
| auto-ack (`no_ack`) | Broker deletes on send. Fast, but a consumer crash **loses messages** |

```mermaid
sequenceDiagram
    participant Q as Queue
    participant C as Consumer
    Q->>C: deliver msg (unacked)
    alt success
        C->>Q: ack
        Q->>Q: delete
    else failure, requeue
        C->>Q: nack (requeue = true)
        Q->>C: redeliver (redelivered flag = true)
    else failure, no requeue
        C->>Q: nack (requeue = false)
        Q->>Q: dead-letter or discard
    else consumer crashes or disconnects
        Q->>Q: requeue automatically
    end
```

A **consumer timeout** (default 30 minutes) closes the channel if a delivery stays unacked too long.

### Prefetch (QoS)

`basic.qos(prefetch_count=N)` limits unacked messages per consumer (or channel).

```mermaid
flowchart LR
    Q[(Queue: 1000 msgs)] -->|prefetch 5| C1[Fast consumer]
    Q -->|prefetch 5| C2[Slow consumer]
```

| Prefetch | Effect |
|---|---|
| 1 | Fairest distribution; lower throughput (network round-trip per message) |
| 10 to 50 | Common sweet spot |
| Unlimited (default if unset) | Fast consumers hog; memory pressure on the client |

### Competing consumers

Several consumers on **one queue** each get different messages (round-robin, bounded by prefetch). This is how you scale work horizontally.

### Ordering

- A single queue is FIFO.
- With **one consumer**, processing order = queue order.
- With **multiple consumers** or prefetch above 1, messages can be *processed* out of order, and requeued messages are redelivered possibly after newer ones.
- To keep order for a key: route that key to one queue with one consumer, or use `x-single-active-consumer`.

---

## 10. End-to-end reliability and delivery guarantees

### In plain words

To be sure a parcel never gets lost you need all links in the chain to be careful: the sender gets a receipt, the warehouse stores it in a fireproof room, and the recipient signs for it. One careless link breaks the guarantee.

### Technical explanation

```mermaid
flowchart LR
    P[Producer<br/>publisher confirms<br/>+ retry] --> X{{Exchange<br/>durable<br/>+ mandatory/AE}}
    X --> Q[(Queue<br/>durable or quorum<br/>+ persistent msgs)]
    Q --> C[Consumer<br/>manual ack<br/>+ idempotent]
```

**Surviving a broker restart needs all three**

| Piece | Protects |
|---|---|
| Durable queue (or quorum queue) | The queue definition |
| Persistent message (`delivery_mode=2`) | The message content (written to disk) |
| Publisher confirms | Tells the producer the message is safe |

| Combination | After restart |
|---|---|
| Transient message in durable queue | Queue exists, message **lost** |
| Persistent message in non-durable queue | Queue **gone**, message gone |
| Persistent message in durable queue (+ confirms) | Message survives |

**Delivery semantics**

| Semantics | How | Risk |
|---|---|---|
| At-most-once | auto-ack, no confirms | Loss |
| At-least-once | manual ack + confirms + requeue on failure | Duplicates |
| Exactly-once | Not provided by the broker. Emulate with at-least-once plus **idempotent consumers** (de-duplicate by `message_id`) | Needs app logic |

---

## 11. Dead-lettering, TTL, retries and delayed messages

### In plain words

Some letters can't be delivered: wrong address, expired, or the recipient keeps refusing it. Instead of the post office re-trying forever, those letters go to a **dead-letter office** where a human can inspect them. For retries, you can park a letter in a "wait 10 seconds" room and then send it back.

### Technical explanation

### Dead letter exchange (DLX)

A message is **dead-lettered** when:

1. A consumer `nack`/`reject`s with `requeue=false`
2. Its **TTL** expires
3. The queue exceeds its **length limit** (with `drop-head` or `reject-publish-dlx`)
4. A quorum queue's **delivery limit** is exceeded

```mermaid
flowchart LR
    P[Producer] --> E{{orders.exchange}} --> Q[orders queue]
    Q -->|nack requeue=false / TTL / overflow| DLX{{orders.dlx}}
    DLX --> DLQ[orders.dlq]
    DLQ --> Ops[Inspect or replay manually]
```

DLX is configured **on the queue** (`x-dead-letter-exchange`, optional `x-dead-letter-routing-key`), ideally via a **policy**. Dead-lettered messages get an `x-death` header recording the reason, source queue, time and a **count** of how many times they died.

### TTL

- **Per queue:** `x-message-ttl` (all messages).
- **Per message:** `expiration` property.
- In classic queues, per-message TTL is only evaluated at the **head** of the queue, so an expired message behind a long-lived one waits.
- `x-expires` deletes an unused **queue** after inactivity.

### Poison messages and retries

Requeueing a message that always fails creates an **infinite loop**. A common safe pattern is a **delayed retry via TTL + DLX**:

```mermaid
flowchart LR
    Main[orders queue] -->|consumer fails: reject| DLX1{{retry.exchange}}
    DLX1 --> Wait["orders.retry<br/>(TTL 10s, no consumers)"]
    Wait -->|TTL expires: dead-letter| MainX{{orders.exchange}}
    MainX --> Main
    Main -->|x-death count above N| Park[orders.parking-lot]
```

1. Failure sends the message to the retry queue (no consumers).
2. After the TTL it dead-letters back to the main exchange.
3. After N attempts (read `x-death` count) send to a **parking-lot** queue for humans.

**Quorum queues** make this simpler: set `x-delivery-limit`, and the broker dead-letters a message after too many redeliveries (recent 4.x versions apply a default limit).

### Delayed messages

- TTL + DLX trick above (one queue per delay value, since TTL is checked at the head).
- **Delayed-message exchange plugin** (`x-delayed-message`): publish with an `x-delay` header; the exchange holds the message then routes it. Convenient, but it keeps timers in Mnesia on one node, so it isn't ideal for very large volumes.

---

## 12. Messaging patterns

### In plain words

Five classic ways of using the post office: a work-sharing pile, a newsletter, subject-specific subscriptions, selective mail by type, and a "send a question and wait for the answer" service.

### Technical explanation

### 12.1 Work queue (competing consumers)

```mermaid
flowchart LR
    P[Producer] --> Q[(task_queue)]
    Q --> W1[Worker 1]
    Q --> W2[Worker 2]
    Q --> W3[Worker 3]
```

Each task goes to exactly one worker. Use manual ack and a small prefetch.

### 12.2 Publish/subscribe

```mermaid
flowchart LR
    P[Publisher] --> F{{fanout}}
    F --> Q1[(queue: service A)]
    F --> Q2[(queue: service B)]
    Q1 --> A[Service A]
    Q2 --> B[Service B]
```

Every subscriber has **its own queue**, so each gets every message.

### 12.3 Routing (direct) and 12.4 Topics

Selective subscriptions using direct or topic exchanges (section 4).

### 12.5 RPC (request/reply)

```mermaid
sequenceDiagram
    participant Client
    participant RQ as rpc_queue
    participant Server
    participant ReplyQ as reply queue
    Client->>RQ: request (reply_to=replyQ, correlation_id=42)
    RQ->>Server: deliver
    Server->>ReplyQ: response (correlation_id=42)
    ReplyQ->>Client: deliver, match correlation_id
```

- `reply_to` tells the server where to answer; `correlation_id` matches response to request.
- **Direct reply-to** (`amq.rabbitmq.reply-to`) avoids creating a reply queue per client.
- Use sparingly: RPC over a broker re-couples services in time. Prefer events when you can.

### 12.6 Other patterns

- **Priority queue:** `x-max-priority` on classic queues (keep levels few).
- **Sharded queues:** consistent-hash exchange to parallelise one logical queue.
- **Saga / event-driven choreography:** services react to each other's events via topic exchanges.
- **Single active consumer:** failover with strict ordering.

---

## 13. Internals: Erlang, processes, storage, flow control

### In plain words

Inside, RabbitMQ is like a company where every task has its own dedicated employee: one person answers the phone, one handles each conversation, one looks after each mailbag. They pass notes to each other and never share a desk. If one employee collapses, a supervisor replaces them without the rest of the company noticing.

### Technical explanation

RabbitMQ runs on the **Erlang/OTP** VM (BEAM), which provides very lightweight processes (millions per node), message-passing between them (no shared memory), and supervision trees for fault isolation.

### Process model

```mermaid
flowchart LR
    Sock[TCP socket] --> Conn[Connection process]
    Conn --> Ch[Channel process]
    Ch -->|"lookup exchange<br/>match bindings"| Q1[Queue process A]
    Ch --> Q2[Queue process B]
    Q1 --> Store[(Disk / memory)]
    Q1 -->|deliver| Ch2[Consumer channel]
    Ch2 --> Conn2[Consumer connection]
```

| Component | Own process? | Role |
|---|---|---|
| TCP connection | yes | Reads and parses frames from the socket |
| Channel | yes | Executes AMQP commands, **performs routing** (exchange lookup and binding match) |
| Queue (classic) | yes (one per queue) | Owns that queue's messages and consumers |
| Quorum queue member | yes (Raft process per replica) | Replicated log |

**Consequences**

- A classic queue is **one process**, so one queue is bounded by roughly one CPU core of throughput. Scale by spreading load across **many queues** (consistent-hash exchange, sharding).
- A crash in one connection or queue process doesn't take down the node.
- Routing happens in the publishing **channel** process, not the queue.

### Storage (classic queues)

- Messages are kept in memory and/or on disk. Modern classic queues (v2 implementation) write most data to disk quickly and keep little in RAM, so long backlogs don't exhaust memory.
- Small messages are stored in the queue's own index; larger ones go in a shared **message store**.
- Persistent messages are written to disk; transient ones may also be paged to disk under memory pressure but are discarded on restart.

### Flow control

```mermaid
flowchart LR
    P[Publisher] -->|blocked / slowed| Conn[Connection]
    Conn -->|credit exhausted| Ch[Channel]
    Ch -->|credit exhausted| Q[Queue process]
    Q -->|slow disk or consumer| X((pressure))
```

1. **Credit-based flow control** between internal processes: a sender may only send as many messages as the next stage has granted credit for. Pressure propagates back to the publisher, which sees its connection in the `flow` state.
2. **Resource alarms** block publishers globally:
   - **Memory alarm:** triggers when memory use passes the high watermark (default **40% of RAM**).
   - **Disk alarm:** triggers when free disk falls below the limit (default **50 MB**; set it much higher in production, e.g. relative to RAM).
   - Blocked connections show as `blocked`; clients receive `connection.blocked` notifications.
3. **TCP backpressure** and **publisher confirms** let producers adapt.

### Metadata

Definitions (exchanges, queues, bindings, users, policies, vhosts) are replicated across the cluster. Historically in **Mnesia**; newer releases are migrating to **Khepri**, a Raft-based metadata store that handles network partitions more predictably (opt-in in early 4.x, becoming the default in later versions).

---

## 14. Queue types: classic, quorum, stream

### In plain words

Three kinds of mailbag:

- **Classic:** a single bag in one office. Simple and fast, but if that office burns down, the bag is gone.
- **Quorum:** the same bag duplicated in three offices that vote on everything. Lose one office, nothing is lost.
- **Stream:** a roll of paper tape. Everything written stays on the tape and any reader can start reading at any point; reading doesn't remove anything.

### Technical explanation

| | Classic | Quorum | Stream |
|---|---|---|---|
| Replication | None (mirroring was **removed in 4.0**) | Yes, Raft | Yes, replicated log |
| After consume | Deleted | Deleted | Kept (until retention) |
| Durability | Optional | Always durable | Always durable |
| Replay | No | No | Yes (offsets) |
| Best for | Transient, single-node, simple work | **Default for data you can't lose** | Fan-out to many readers, replay, very high throughput |
| Poison handling | Manual (TTL/DLX) | Built-in `delivery-limit` | n/a |
| Message order | FIFO | FIFO | Append order |
| Exclusive / transient | Supported | Not supported | Not supported |

### 14.1 Quorum queues (Raft)

```mermaid
flowchart TB
    P[Publisher] --> L["Leader (node 1)"]
    L -->|replicate log| F1["Follower (node 2)"]
    L -->|replicate log| F2["Follower (node 3)"]
    F1 -->|ack| L
    F2 -->|ack| L
    L -->|"majority (2 of 3) reached: publisher confirm"| P
    L --> C[Consumer]
```

- One **leader** handles all reads/writes; **followers** replicate a write-ahead log.
- A publish is committed (and confirmed) once a **majority** has written it to disk.
- If the leader dies, followers **elect** a new leader.
- Use an **odd** cluster/replica count (3 or 5).

| Replicas | Majority | Nodes you can lose |
|---|---|---|
| 3 | 2 | 1 |
| 5 | 3 | 2 |

With 3 replicas: lose 1 node and the queue continues; lose 2 and there is no majority, so writes stop (data is not lost, and service resumes when a node returns).

### 14.2 Streams

- Append-only log with **retention** by size or age.
- Consumers choose where to start (`first`, `last`, `next`, an offset, a timestamp) and track their own offsets (or use server-side offset tracking).
- Accessible through the AMQP 0-9-1 client (with an offset argument) or the dedicated **stream protocol** (port 5552) for maximum throughput.
- **Super streams:** partitioned streams for scaling and ordering per key (Kafka-like).

### 14.3 When to choose which

```mermaid
flowchart TD
    A{Need replay or many independent readers of the same data?} -->|yes| S[Stream]
    A -->|no| B{Can you afford to lose messages on node failure?}
    B -->|no| Q[Quorum queue]
    B -->|yes, transient or short-lived| C[Classic queue]
```

---

## 15. Clustering, high availability, federation, shovel

### In plain words

A cluster is several offices acting as one company: you can phone any of them. Careful: each mailbag still *lives* in one office unless you choose a replicated type. **Federation** and **Shovel** are courier services that move letters between separate companies or distant cities.

### Technical explanation

### Clustering

```mermaid
flowchart TB
    LB[Load balancer / HAProxy] --> N1[Node 1]
    LB --> N2[Node 2]
    LB --> N3[Node 3]
    N1 --- N2
    N2 --- N3
    N1 --- N3
    subgraph Shared["Replicated across all nodes"]
        M[Metadata: exchanges, queues, bindings, users, policies]
    end
```

- All nodes share **metadata**. Queue **contents** live where the queue lives:
  - classic: on one node only (other nodes proxy to it)
  - quorum / stream: on the replica nodes
- Clients may connect to **any** node; use a load balancer or give clients a node list.
- Nodes must share the same **Erlang cookie** and be able to resolve each other's hostnames.
- **Peer discovery** mechanisms: static config, DNS, Kubernetes, Consul, etcd, AWS.
- Cluster ports: `4369` (epmd), `25672` (inter-node). Run clusters on a **low-latency LAN**, not across WANs.

### Network partitions

Handled via `cluster_partition_handling`:

| Mode | Behaviour |
|---|---|
| `pause_minority` | Minority side pauses itself (recommended for consistency, needs 3+ nodes) |
| `autoheal` | Picks a winner and restarts losers after the partition ends |
| `ignore` | Do nothing (risky; only for very reliable links) |

Quorum queues rely on Raft majority, so they are safe against split-brain.

### High availability checklist

- Use **quorum queues** (not classic) for important data.
- 3 or 5 nodes, spread across availability zones with low latency.
- Publisher confirms and manual acks.
- Clients reconnect automatically and re-declare topology.
- On Kubernetes, use the **RabbitMQ Cluster Operator**.

### Federation vs Shovel (cross-site)

```mermaid
flowchart LR
    subgraph Site1["Broker A (upstream)"]
        EA{{exchange}}
    end
    subgraph Site2["Broker B (downstream)"]
        EB{{federated exchange}}
    end
    EA -.->|federation link| EB
    subgraph Shovel["Shovel"]
        SQ[(source queue)] ==>|moves messages| DX{{destination exchange}}
    end
```

| | Federation | Shovel |
|---|---|---|
| Purpose | Share exchanges/queues between loosely coupled brokers/clusters | Reliably move messages from a source to a destination |
| Model | Downstream pulls from upstream; topology-aware | Simple consumer plus publisher pair |
| Typical use | Multi-datacenter, WAN, geo-distribution | Migrations, bridging, one-way links |
| Configured | Per exchange/queue via policy | Statically or dynamically (parameters) |

---

## 16. Protocols and ports

### In plain words

Different clients "speak different languages" to the same post office. RabbitMQ has interpreters for all the common ones.

### Technical explanation

| Protocol | Notes | Default port |
|---|---|---|
| AMQP 0-9-1 | Native model (exchanges, bindings, queues). Most clients | 5672 (TLS: 5671) |
| AMQP 1.0 | Standardised wire protocol; broker-model agnostic | 5672 |
| MQTT | Lightweight IoT pub/sub (topics map to a topic exchange) | 1883 (TLS: 8883) |
| STOMP | Simple text protocol | 61613 |
| RabbitMQ Stream | High-throughput protocol for stream queues | 5552 |
| HTTP management API/UI | Admin and monitoring | 15672 |
| Prometheus metrics | `rabbitmq_prometheus` plugin | 15692 |
| Inter-node / epmd | Clustering | 25672 / 4369 |

Client libraries exist for Java (Spring AMQP, amqp-client), .NET, Python (pika, kombu), Node.js (amqplib), Go, Ruby, PHP and more.

---

## 17. Security

### In plain words

Who may enter the building (authentication), which floors they may enter (vhost), and what they may do there (create rooms, drop letters, collect letters): permissions.

### Technical explanation

- **Authentication:** username/password by default; also x509 client certificates, LDAP, OAuth 2.0/JWT.
- **Default `guest/guest` user** works only from localhost. **Delete or change it** in production.
- **Authorisation** is per user per vhost with three regex permissions:

| Permission | Allows |
|---|---|
| configure | Declare/delete exchanges and queues matching the regex |
| write | Publish to exchanges / bind queues matching the regex |
| read | Consume from queues / bind exchanges matching the regex |

- **Topic permissions** can restrict routing keys on topic exchanges.
- **User tags** control the management UI: `administrator`, `monitoring`, `management`, `policymaker`.
- **TLS** for client connections and for inter-node traffic.
- **Good practice:** one vhost per application or environment, least-privilege users per service, rotate credentials, restrict the management port to internal networks.

```bash
rabbitmqctl add_user orders_svc 'S3cret!'
rabbitmqctl add_vhost /orders
rabbitmqctl set_permissions -p /orders orders_svc "^orders\..*" "^orders\..*" "^orders\..*"
rabbitmqctl set_user_tags orders_svc monitoring
```

---

## 18. Policies, monitoring and operations

### In plain words

Policies are **house rules** you can change without rebuilding the rooms ("all queues starting with `orders` expire messages after an hour"). Monitoring is the dashboard that tells you the post office is jammed before customers complain.

### Technical explanation

### Policies

A policy applies settings (TTL, max length, DLX, queue type limits, federation) to every queue/exchange whose name matches a regex, **dynamically**, without redeploying clients.

```bash
rabbitmqctl set_policy -p /orders orders-dlx "^orders\." \
  '{"dead-letter-exchange":"orders.dlx","message-ttl":3600000}' --apply-to queues
```

Prefer policies over hard-coding arguments in application code, because changing queue arguments in code later causes `PRECONDITION_FAILED`.

### Tools

| Tool | Use |
|---|---|
| Management UI (`:15672`) | Browse exchanges, queues, bindings, connections, publish/get test messages |
| `rabbitmqctl` | Node control, users, vhosts, policies, queue/connection listing |
| `rabbitmq-diagnostics` | Health checks, memory breakdown, listeners, alarms |
| `rabbitmq-plugins` | Enable plugins (`rabbitmq_management`, `rabbitmq_shovel`, ...) |
| `rabbitmqadmin` | Scripted declarations |
| Prometheus + Grafana | Time-series monitoring and alerting |

### What to monitor

| Metric | Why it matters |
|---|---|
| Queue depth (`messages_ready`) | Growing means consumers are too slow or down |
| `messages_unacknowledged` | Stuck consumers or too-high prefetch |
| Publish vs deliver/ack rate | Imbalance shows backlog trend |
| Consumer count per queue | Zero consumers means a silent failure |
| Memory / disk alarms | Publishers get blocked |
| File descriptors, sockets | Connection leaks hit OS limits |
| Connection and channel counts | Leaks, per-request connections |
| Node health, cluster partitions | Availability |
| Dead-letter queue depth | Failing messages |

---

## 19. Spring Boot integration

### In plain words

Spring Boot wraps the low-level plumbing: you declare your exchange, queue and binding as beans, send messages with `RabbitTemplate`, and receive them with a single `@RabbitListener` annotation.

### Technical explanation

**Dependency**

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

**`application.yml`**

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: orders_svc
    password: S3cret!
    virtual-host: /orders
    publisher-confirm-type: correlated   # async publisher confirms
    publisher-returns: true              # return unroutable messages
    template:
      mandatory: true
    listener:
      simple:
        acknowledge-mode: auto           # ack on success, reject on exception
        prefetch: 20
        default-requeue-rejected: false  # failures go to DLX, not an infinite loop
        retry:
          enabled: true
          initial-interval: 2s
          multiplier: 2.0
          max-attempts: 4
```

**Topology**

```java
@Configuration
public class RabbitConfig {

    public static final String EXCHANGE = "orders.exchange";
    public static final String QUEUE    = "orders.created";
    public static final String DLX      = "orders.dlx";
    public static final String DLQ      = "orders.created.dlq";

    @Bean TopicExchange ordersExchange() { return new TopicExchange(EXCHANGE, true, false); }
    @Bean DirectExchange deadLetterExchange() { return new DirectExchange(DLX); }

    @Bean Queue ordersQueue() {
        return QueueBuilder.durable(QUEUE)
                .quorum()                                   // replicated, durable
                .withArgument("x-dead-letter-exchange", DLX)
                .withArgument("x-dead-letter-routing-key", DLQ)
                .withArgument("x-delivery-limit", 5)
                .build();
    }
    @Bean Queue deadLetterQueue() { return QueueBuilder.durable(DLQ).build(); }

    @Bean Binding ordersBinding() {
        return BindingBuilder.bind(ordersQueue()).to(ordersExchange()).with("order.created.#");
    }
    @Bean Binding dlqBinding() {
        return BindingBuilder.bind(deadLetterQueue()).to(deadLetterExchange()).with(DLQ);
    }

    @Bean MessageConverter jsonConverter() { return new Jackson2JsonMessageConverter(); }
}
```

**Producer with confirms**

```java
@Service
@RequiredArgsConstructor
public class OrderPublisher {
    private final RabbitTemplate template;

    public void publish(OrderCreated event) {
        CorrelationData corr = new CorrelationData(event.id());
        template.convertAndSend(RabbitConfig.EXCHANGE, "order.created.eu", event, corr);
        corr.getFuture().whenComplete((confirm, ex) -> {
            if (ex != null || !confirm.isAck()) {
                // retry, persist for outbox, or alert
            }
        });
    }
}
```

**Consumer**

```java
@Component
public class OrderListener {

    @RabbitListener(queues = RabbitConfig.QUEUE)
    public void onOrder(OrderCreated event) {
        if (alreadyProcessed(event.id())) return;      // idempotency
        process(event);                                // exception => retry, then DLQ
    }
}
```

**Spring AMQP things to remember**

| Fact | Consequence |
|---|---|
| Default `defaultRequeueRejected = true` | A throwing listener requeues forever unless you change it |
| `AmqpRejectAndDontRequeueException` | Throw it for non-retryable errors, to dead-letter immediately |
| Default prefetch is 250 | Lower it for slow or heavy handlers |
| `RabbitAdmin` auto-declares queues/exchanges/bindings on connection | Topology changes with different arguments cause `PRECONDITION_FAILED` |
| `@Transactional` and the broker | Not part of the DB transaction. Use the **transactional outbox** pattern for DB + message consistency |

**Transactional outbox (DB + broker consistency)**

```mermaid
flowchart LR
    S[Service] -->|one DB transaction| DB[(Orders + Outbox table)]
    DB --> R[Outbox relay]
    R -->|publish + confirm| E{{Exchange}}
```

---

## 20. Performance tuning and best practices

### In plain words

Keep the mailbags nearly empty, don't send giant parcels, don't open a new phone line for each letter, and spread work over several mailbags rather than one.

### Technical explanation

**Throughput**

- Reuse **long-lived connections** and per-thread channels; never open a connection per message.
- Use **async publisher confirms** and batch publishing.
- Set a sensible **prefetch** (start around 10 to 50 and measure).
- Keep **messages small**; store big payloads elsewhere.
- Use several queues and the **consistent-hash exchange** to exceed single-queue limits.
- Use transient messages only where loss is truly acceptable (persistence costs disk IO).
- Avoid very large numbers of queues, channels and consumers with tiny traffic each; they use memory.

**Reliability**

- Quorum queues for important data; streams for replay.
- Manual acks (or Spring AUTO) plus **idempotent** consumers.
- Set **DLX + delivery limit**; monitor the DLQ.
- Set **max-length** or TTL to bound queues; choose `reject-publish` overflow when you prefer back-pressure to data loss.
- Handle `connection.blocked` and reconnect with backoff.

**Operations**

- Keep queues short: a growing queue is a symptom, alert on it.
- Set disk free limit and memory watermark appropriately; leave headroom on disk.
- Raise OS file-descriptor limits.
- Use policies for queue settings; keep topology in code or definitions files.
- Upgrade with feature flags and rolling upgrades; test client reconnection.
- Separate vhosts and users per application.

---

## 21. Common pitfalls

| Pitfall | Why it hurts | Fix |
|---|---|---|
| Publishing to an exchange with no bindings | Message silently dropped | `mandatory` flag, alternate exchange, declare topology first |
| Reading `*` as "anything" | Misses multi-word keys | `*` = one word, `#` = zero or more |
| Transient message in durable queue | Lost on restart | `delivery_mode=2` + confirms |
| Auto-ack with slow processing | Loss on crash | Manual ack |
| Infinite requeue loop (poison message) | CPU burn, blocked queue | DLX, delivery limit, retry limit |
| Unlimited prefetch | One consumer hoards, memory spike | Set `basic.qos` |
| Connection per message | Slow, resource exhaustion | Pool connections, reuse channels |
| Sharing channels across threads | Race conditions, protocol errors | One channel per thread |
| Single hot classic queue | One-core ceiling | Shard with several queues |
| Huge messages | Memory and disk pressure | Pass references |
| Long unacked deliveries | Consumer timeout closes channel | Ack promptly or raise timeout deliberately |
| Mixing queue arguments between deployments | `PRECONDITION_FAILED` | Use policies, delete and recreate in dev |
| Expecting exactly-once | Duplicates on redelivery | Idempotent consumers |
| Even-sized quorum clusters | No gain in fault tolerance | 3 or 5 nodes |
| Ignoring alarms | Publishers blocked | Alert on memory and disk |
| Relying on guest/guest | Security risk | Remove, create per-service users |

---

## 22. RabbitMQ vs Kafka vs ActiveMQ

### In plain words

RabbitMQ and ActiveMQ are **post offices**: they sort, deliver and then discard letters. Kafka is a **library of newspapers**: everything is stored and anyone can read from any shelf and date.

### Technical explanation

| | RabbitMQ | ActiveMQ (Classic / Artemis) | Kafka |
|---|---|---|---|
| Model | Smart broker, simple consumer | Smart broker, JMS-centric | Distributed commit log |
| Language | Erlang | Java | Java/Scala |
| Main API/protocol | AMQP 0-9-1 (+ AMQP 1.0, MQTT, STOMP) | JMS, AMQP, MQTT, STOMP, OpenWire | Kafka protocol |
| Routing | Very flexible (exchanges and bindings) | Good (JMS selectors, virtual topics) | Basic (topic + partition key) |
| After consumption | Deleted | Deleted | Retained until retention expires |
| Replay | Only with streams | No | Yes |
| Ordering | Per queue (with one consumer) | Per queue | Per partition |
| Throughput | Tens of thousands msg/s per queue; scale with queues | Moderate | Hundreds of thousands to millions msg/s |
| Per-message controls | TTL, priority, DLX, acks, delay | TTL, priority, scheduling | Limited |
| Best fit | Task queues, microservice messaging, complex routing, RPC | Legacy Java/JMS systems | Event streaming, analytics, event sourcing, data pipelines |

**Rule of thumb:** need rich routing and per-message handling, choose RabbitMQ. Need a durable event log with replay and huge volumes, choose Kafka (or RabbitMQ Streams for moderate cases). Heavy JMS legacy, consider ActiveMQ.

---

## 23. Interview questions and answers

**1. Does a producer send messages directly to a queue?**
No. It publishes to an exchange. The default exchange makes it look direct because every queue is bound to it by its own name.

**2. What are the four exchange types?**
Direct (exact key match), fanout (broadcast), topic (wildcard patterns), headers (match on headers).

**3. Difference between `*` and `#` in topic exchanges?**
`*` matches exactly one word; `#` matches zero or more words.

**4. What happens if a message matches no binding?**
It is dropped silently, unless `mandatory` returns it to the producer or an alternate exchange catches it.

**5. Can a queue have multiple bindings?**
Yes: several keys, several exchanges. A queue still receives only one copy of a message per publish.

**6. How do you make sure a message survives a broker restart?**
Durable queue (or quorum queue), persistent message (`delivery_mode=2`), and publisher confirms.

**7. Transient message in a durable queue, then the broker restarts. Result?**
The queue remains, the message is lost.

**8. What are publisher confirms and why use them?**
The broker acknowledges that it has taken responsibility for a message (persisted/replicated). Without them, the producer can't know a message wasn't lost.

**9. Difference between `ack`, `nack` and `reject`?**
`ack` completes; `nack` can fail multiple messages, with or without requeue; `reject` fails one message. With requeue false they dead-letter or discard.

**10. What happens if a consumer dies before acking?**
The broker requeues the message and redelivers it (flagged `redelivered`). Hence at-least-once delivery.

**11. What is prefetch?**
The cap on unacked messages per consumer/channel (`basic.qos`). It balances fairness and throughput.

**12. Does RabbitMQ guarantee ordering?**
Per queue, FIFO. Processing order is only guaranteed with a single consumer and no requeue effects. Parallel consumers or prefetch above 1 can reorder processing.

**13. Does RabbitMQ provide exactly-once delivery?**
No. Use at-least-once with idempotent consumers.

**14. What is a dead letter exchange?**
An exchange that receives messages that were rejected (no requeue), expired, overflowed, or exceeded a delivery limit.

**15. How do you handle poison messages?**
Limit retries (delivery limit or x-death count), use delayed retry via TTL + DLX, and finally park in a DLQ.

**16. How would you implement delayed retry?**
Dead-letter to a retry queue with TTL and no consumers; on expiry it dead-letters back to the main exchange. Or use the delayed-message plugin.

**17. Classic vs quorum vs stream queues?**
Classic: single-node, simple. Quorum: Raft-replicated, durable, safe default. Stream: replicated append-only log with replay.

**18. How do quorum queues work?**
A leader replicates a log to followers via Raft; a write is committed on majority. A new leader is elected on failure. Use odd replica counts.

**19. With 3 quorum replicas, how many nodes can fail?**
One. Losing two removes the majority, and writes stop until a node returns.

**20. Why is one classic queue a bottleneck?**
It is a single Erlang process, so roughly one core. Spread across queues (consistent-hash exchange).

**21. Connection vs channel?**
A connection is a costly TCP link; channels are lightweight virtual connections multiplexed over it. Use one channel per thread.

**22. What is a virtual host?**
A namespace with its own exchanges, queues, bindings and permissions; used for isolation.

**23. What triggers flow control and alarms?**
Credit-based flow control between internal processes; memory (default 40% RAM) and disk-free alarms block publishers.

**24. What is a network partition and how is it handled?**
Nodes lose contact. Use `pause_minority` (or rely on quorum queues' majority) to avoid split-brain.

**25. Federation vs Shovel?**
Federation links exchanges/queues across loosely coupled brokers (downstream pulls); Shovel is a simple reliable mover of messages from a source to a destination.

**26. How is RPC done over RabbitMQ?**
Client sends with `reply_to` and `correlation_id`; server responds to the reply queue; client matches by correlation id. Direct reply-to avoids per-client queues.

**27. Why does a Spring `@RabbitListener` loop forever on exceptions?**
Default requeue-on-reject. Set `default-requeue-rejected=false`, use retry with backoff, and a DLQ.

**28. RabbitMQ vs Kafka?**
RabbitMQ: smart routing, per-message acks, messages removed after consumption, task/microservice messaging. Kafka: partitioned retained log, replay, very high throughput.

**29. How do you scale consumers?**
Add consumers on the same queue (competing consumers), tune prefetch, and shard across queues when one queue is the bottleneck.

**30. How do you keep DB and message publication consistent?**
Transactional outbox: write the event to an outbox table in the same DB transaction and relay it to RabbitMQ with confirms.

**31. What is a single active consumer?**
A queue option where only one consumer receives messages at a time and others are standbys, giving ordering plus failover.

**32. What happens to unroutable messages with publisher confirms enabled?**
They are confirmed (acked) once the broker determines they are unroutable; with `mandatory` they are also returned via `basic.return` first.

---

## 24. Cheat sheet and glossary

### One-page flow

```mermaid
flowchart LR
    P[Producer] -->|"exchange + routing key"| E{{Exchange}}
    E -->|"binding"| Q[(Queue)]
    Q -->|"push, prefetch N"| C[Consumer]
    C -->|ack| Q
    Q -->|"reject / TTL / limit"| DLX{{DLX}} --> DLQ[(DLQ)]
```

### Decision cheat sheet

| Question | Answer |
|---|---|
| Broadcast to many services | Fanout, one queue per service |
| Selective subscriptions | Topic exchange |
| Distribute work | One queue, many consumers, manual ack, small prefetch |
| Never lose data | Quorum queue + persistent + confirms + manual ack |
| Replay or huge fan-out | Stream |
| Handle failures | DLX + delivery limit + parking lot |
| One queue too slow | Shard with consistent-hash exchange |
| Keep order | One queue, one (or single-active) consumer |
| Avoid duplicates | Idempotent consumer using `message_id` |

### Glossary

| Term | Meaning |
|---|---|
| AMQP | Advanced Message Queuing Protocol |
| Ack / Nack | Positive / negative acknowledgement from consumer (or broker to publisher) |
| Alternate exchange | Catch-all for unroutable messages |
| Binding | Link between exchange and queue (with key) |
| Broker | RabbitMQ server |
| Channel | Lightweight virtual connection within a connection |
| Consumer | Receives messages |
| DLX / DLQ | Dead letter exchange / queue |
| Durable | Survives broker restart |
| Exchange | Routing component |
| Federation | Cross-broker exchange/queue linking |
| Khepri | Raft-based metadata store replacing Mnesia |
| Mandatory | Publish flag: return if unroutable |
| Persistent | Message marked to be written to disk |
| Prefetch | Max unacked messages per consumer |
| Publisher confirm | Broker receipt for a publish |
| Quorum queue | Raft-replicated queue |
| Raft | Consensus algorithm used for replication |
| Routing key | Label on a message used for routing |
| Shovel | Plugin that moves messages between brokers/queues |
| Stream | Replicated append-only log queue type |
| TTL | Time to live |
| vhost | Virtual host, logical broker partition |

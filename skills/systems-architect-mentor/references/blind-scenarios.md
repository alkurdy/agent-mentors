# Blind Architecture Scenario Deck (Zero-Spoiler Drills)

Use this deck whenever the learner asks for **"blind scenarios"**, **"no-spoiler drills"**, or practice choosing architectural components from raw constraints without headings giving away the answer.

## Delivery Rules (STRICT)

1. **Never Reveal Category or Tool Names:** Present ONLY the neutral title and **Raw Constraints**. Do NOT hint whether the case is about queues, caches, databases, proxies, or containers.
2. **Require Commitment First:** Before opening or referencing the **Mentor Scoring Key** at the bottom, ask the learner to commit to:
   - The **core mechanism** needed (and why brand/tool `X` beats `Y` on the 5 axes).
   - **What fails** if traffic spikes 10x or one node dies.
3. **Only Reveal After Commitment:** Grade their reasoning against `references/technology-selection-matrix.md` and expose any over-engineering trap.

---

## Blind Cases (Present Prompts Only)

### Case 01: Bursty Document Processing
- **Traffic:** Steady 20 req/s, spikes to 1,500 req/s every weekday at 5:00 PM for 10 minutes.
- **Work per Request:** Generates PDF invoice + sends email (~1.8s CPU + external SMTP wait).
- **SLA:** User HTTP call must return `"Accepted"` in `< 100 ms`; PDFs can finish within 2 minutes.
- **Durability / Replay:** Each invoice is processed once and discarded after confirmation; only 1 worker pool consumes jobs.
- **Team:** 4 backend engineers.

### Case 02: One Write, Four Downstream Reactors
- **Traffic:** 4,000 order-completed writes/s steady, up to 20,000/s during sales.
- **Consumer Need:** Billing, fraud-scoring, warehouse fulfillment, and analytics must all read the **same stream of events independently**—and analytics often breaks and needs to re-read the last 3 days of history.
- **Ordering:** Per `order_id` must stay ordered.
- **Ops Budget:** Dedicated platform team available.

### Case 03: Slow Shared Read Bottleneck
- **Traffic:** 25,000 reads/s, 80 writes/s.
- **Bottleneck:** Eight stateless web servers hit one relational DB repeatedly for the exact same user session lookups and homepage featured items (`p99` DB CPU at 92%).
- **Consistency / Retention:** Session/featured data can tolerate short TTLs or explicit invalidation; primary transactions must remain ACID.

### Case 04: Heavy Analytics Starving Live Checkouts
- **Traffic:** 600 transactional writes/s (orders/payments); 5 internal analysts run `GROUP BY` / multi-month aggregation queries across 400M historical rows.
- **Symptom:** Every time analysts pull a monthly report, checkout latency jumps from 15 ms to 4 seconds.
- **Latency Tolerance:** Analytics reports tolerate 1–5 minute freshness lag; checkouts need sub-20 ms ACID commits.

### Case 05: Public Partner Traffic Surge & Auth Sprawl
- **Context:** Six internal microservices are now being opened to 200 external B2B partner apps.
- **Symptom:** Each team implemented different JWT checks (or forgot them), and one buggy partner script DDoS'd the inventory service with 40k req/s.
- **Need:** Unified perimeter auth, per-partner rate limits, and clean route mapping before internal pods see traffic.

### Case 06: Massive Sensor Flood Across Regions
- **Traffic:** 650,000 IoT sensor heartbeats/s written continuously from 2M devices across US & EU.
- **Access Pattern:** Every query fetches either latest device state or time-bucketed rows by `(device_id, day)`. **Zero multi-table JOINs** needed.
- **Latency / Uptime:** Single-node DB died months ago; writes must succeed even if one datacenter link degrades.

### Case 07: Two-Engineer Product Launch
- **Context:** 2 engineers building an internal B2B SaaS CRM from scratch. Year-1 peak: ~15 req/s, 50 GB relational data, strict customer budgets.
- **Temptation:** Engineer B wants microservices in Kubernetes + Kafka + Cassandra "so it scales later."
- **Constraints:** Need fast shipping, relational JOINs, ACID transactions, and minimal on-call burden.

### Case 08: Zero-Trust East-West Pod Traffic
- **Context:** 45 decoupled microservices already running in a cluster across 4 teams.
- **Compliance Audit Finding:** Internal traffic inside the cluster is unencrypted HTTP; teams also lack consistent timeout retries, circuit breaking, and per-hop latency tracing between internal services.
- **Need:** Enforce mutual authentication + telemetry between internal services without rewriting app code in 4 languages.

### Case 09: Spiky Webhook Handler With Near-Zero Idle
- **Traffic:** Processes incoming Stripe/GitHub webhooks: 0 req/s for 90% of the night, sudden bursts of 800 concurrent calls for 30 seconds.
- **Work per Call:** Stateless JSON signature verify + 1 DB write (~150 ms).
- **Goal:** Pay near `$0` at night while absorbing sudden bursts with zero manual node scaling.

### Case 10: Uploaded User Media & Thumbnails
- **Traffic:** Users upload 10 MB–200 MB raw videos/images; multiple stateless app servers must read/serve files across regions with 99.999999999% durability.
- **Anti-Pattern Seen:** Team tried storing blobs on local VM block volumes or inside PostgreSQL `BYTEA` columns.

---

## Mentor Scoring Key (SPOILER — Read Only After Learner Commits)

| Case | Optimal Mechanism / Class | Concrete Exemplars | Deciding Invariant / Anti-Trap |
| :--- | :--- | :--- | :--- |
| **01** | **Work Queue (Smart Broker)** | RabbitMQ / AWS SQS | Single consumer pool deletes jobs after ack; Kafka is operational overkill here. |
| **02** | **Append-Only Event Log** | Apache Kafka / Redpanda | Independent consumer offsets + 3-day replay; queues delete messages too early. |
| **03** | **In-Memory Cache Tier** | Redis / Memcached | Keep ACID DB as source of truth; offload 99% read pressure into RAM ($O(1)$ lookups). |
| **04** | **Separate OLTP & OLAP Stores** | Postgres (OLTP) + ClickHouse/DuckDB/Snowflake (OLAP) | Row-oriented B-tree chokes on 400M-row full scans; columnar OLAP isolates analytics. |
| **05** | **API Gateway (+ Edge Proxy)** | Kong / Traefik / AWS API GW | Centralizes auth, rate-limiting, and routing at the boundary instead of duplicating per service. |
| **06** | **Wide-Column / Partitioned KV** | Cassandra / ScyllaDB / DynamoDB | LSM-tree + partition-key writes sustain 650k/s multi-region; relational JOINs aren't needed. |
| **07** | **Modular Monolith + RDBMS + Reverse Proxy** | Postgres + NGINX/Caddy on 1–2 nodes | **Anti-overengineering check:** K8s/Kafka/Cassandra bankrupt a 2-person team's velocity. |
| **08** | **Service Mesh (East-West)** | Envoy / Istio / Linkerd | Perimeter API Gateways don't encrypt/trace pod-to-pod internal traffic; sidecars/eBPF mesh solves mTLS + circuit breakers cleanly. |
| **09** | **Serverless Functions** | AWS Lambda / Cloudflare Workers | Ephemeral event bursts with 90% idle time fit scale-to-zero isolates (avoid idle daemon cost). |
| **10** | **Object Storage (+ CDN)** | AWS S3 / MinIO / GCS | Flat HTTP namespace gives extreme durability & cheap GB/month; block disks fail multi-node sharing and DB blobs bloat backups/RAM. |

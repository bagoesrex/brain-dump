# System Design - Cheat Sheet

## 1. Alur Berpikir System Design

Urutan yang jarang salah: **requirement → constraint → estimasi → komponen → bottleneck → tradeoff**.

| Langkah | Pertanyaan Kunci |
| --- | --- |
| **1. Functional requirement** | Sistem ini harus bisa apa? Fitur inti apa yang wajib jalan? |
| **2. Non-functional requirement** | Berapa user/request? Butuh latency berapa? Availability berapa? Konsistensi data seketat apa? |
| **3. Constraint** | Budget, waktu, ukuran tim, keahlian tim, regulasi (data pribadi, on-premise). |
| **4. Estimasi kapasitas** | QPS, storage, bandwidth (lihat bagian 2). |
| **5. Pilih komponen** | App server, database, cache, queue, storage, CDN — pilih yang paling sederhana yang memenuhi requirement. |
| **6. Cari bottleneck** | Bagian mana yang pecah duluan saat traffic naik 10×? |
| **7. Tulis tradeoff** | Setiap keputusan punya biaya. Tulis apa yang dikorbankan. |

**Prinsip inti:**
- **YAGNI untuk arsitektur** — jangan bangun untuk skala yang belum ada.
- **Boring technology** — teknologi membosankan yang tim paham mengalahkan teknologi baru yang keren.
- **Konsistensi vs availability** — pilih salah satu sebagai prioritas (lihat CAP di bagian 5).
- **Ukur dulu, optimasi kemudian** — optimasi tanpa data = tebak-tebakan.

---

## 2. Estimasi Kapasitas (Back-of-Envelope)

| Angka Acuan | Nilai |
| --- | --- |
| 1 hari | 86.400 detik (≈ 10^5) |
| 1 bulan | ≈ 2,6 juta detik |
| **1 juta request/hari** | **≈ 12 QPS** (rata-rata) |
| 1 miliar request/hari | ≈ 12.000 QPS |

**Rumus cepat:**

```text
QPS        = (DAU × request per user per hari) / 86.400
Peak QPS   = QPS rata-rata × 2..5 (jam sibuk)
Storage    = jumlah record × ukuran record × retensi
Bandwidth  = QPS × ukuran payload
Cache size = data panas × rasio yang ingin di-cache (biasanya 20% data = 80% request)
```

**Latensi acuan (penting untuk memilih pola):**

| Operasi | Latensi |
| --- | --- |
| Baca dari RAM | ~100 ns |
| Baca random dari SSD | ~16 µs |
| Round trip dalam satu datacenter | ~0.5 ms |
| Disk seek | ~2–10 ms |
| Round trip antar benua | ~100–150 ms |

**Aturan praktis:** kalau data bisa disimpan di cache dan toleran basi beberapa detik, cache. Kalau butuh round trip lintas benua per request, itu bottleneck desain — bawa data lebih dekat ke user (CDN, replica, edge).

**Rasio read/write menentukan arsitektur:**
- Read-heavy (90%+ baca): cache + read replica.
- Write-heavy: queue + batch write, sharding by write key.
- Seimbang: mulai sederhana, satu Postgres dengan index yang benar sering cukup sampai puluhan ribu QPS baca.

---

## 3. Pemilihan Tech Stack

**Kerangka keputusan — nilai tiap kandidat 1–5:**

| Kriteria | Yang Dinilai |
| --- | --- |
| Kecocokan requirement | Apakah stack ini menyelesaikan masalah inti tanpa banyak akal-akalan? |
| Keahlian tim | Tim bisa produktif dalam hitungan hari atau minggu? |
| Ekosistem | Library, dokumentasi, komunitas, jawaban di Stack Overflow/forum. |
| Biaya operasional | Managed vs self-hosted, biaya egress, biaya per request. |
| Time-to-market | Seberapa cepat fitur pertama bisa rilis? |
| Exit cost | Seberapa sulit pindah nanti? (data lock-in, proprietary API) |
| Hiring | Mudah cari orang yang paham stack ini? |

**Default stack yang susah salah (2026):**

| Layer | Pilihan Aman | Kapan Naik Level |
| --- | --- | --- |
| **Frontend web** | Next.js (React) atau SvelteKit; Vite + React untuk SPA internal | SPA murni kalau SEO tidak penting dan app berat interaktif |
| **Mobile** | React Native + Expo (satu tim web bisa ikut) | Native (Swift/Kotlin) kalau butuh fitur hardware berat/game |
| **Backend** | TypeScript (NestJS/Hono) atau Go; Laravel/Django kalau tim sudah di sana | gRPC/internal service kalau komunikasi antar-service jadi panas |
| **Database utama** | **PostgreSQL** (JSONB, full-text, pgvector sekaligus) | MySQL kalau ekosistem tim di sana; SQLite untuk app kecil/edge |
| **Cache** | Redis (atau Valkey) | — |
| **Queue/job** | Redis + BullMQ (TS), Sidekiq (Ruby), atau SQS | Kafka kalau butuh event log besar & replay |
| **Search** | PostgreSQL full-text dulu | Meilisearch/Typesense → Elasticsearch kalau butuh ranking kompleks |
| **Object storage** | S3 atau Cloudflare R2 (egress murah) | — |
| **Deploy** | Vercel (frontend), Fly.io/Railway/VPS + Docker (backend) | Kubernetes hanya kalau sudah multi-service, multi-tim, dan ada yang mengoperasikan |
| **CI/CD** | GitHub Actions | — |
| **Monitoring** | Sentry + uptime check; OpenTelemetry + Grafana/Prometheus saat serius | — |

**Aturan pemilihan:**
1. **Satu bahasa untuk produk kecil** — kurangi context switching (TS di mana-mana, atau Go di mana-mana).
2. **Managed service dulu** — waktu engineer lebih mahal daripada biaya managed DB.
3. **Pilih yang bisa di-deploy ulang dalam 1 hari** — hindari platform yang butuh 2 minggu setup.
4. **Jangan pilih stack untuk CV** (resume-driven development) atau karena hype.

---

## 4. Arsitektur Umum

| Gaya | Kapan Dipakai | Kapan Dihindari |
| --- | --- | --- |
| **Monolith** | Default untuk hampir semua produk baru. 1 deploy, 1 database, debugging gampang. | Tim > 20 engineer yang saling blokir saat deploy. |
| **Modular monolith** | Monolith dengan batas modul jelas (folder/domain terpisah). Titik terbaik untuk 90% kasus. | — (ini pilihan paling sering benar) |
| **Microservices** | Butuh scaling per-service, tim otonom per domain, bahasa berbeda per service. | Tim kecil, domain belum stabil, butuh cepat. Ini cara tercepat bikin *distributed monolith*. |
| **Serverless (FaaS)** | Traffic spiky/tidak teratur, job ringan, webhook handler, cron. | Proses berat/lama (>15 menit), butuh WebSocket stateful, cold start tidak toleran. |
| **Event-driven** | Alur async: email, notifikasi, sinkronisasi antar sistem, audit log. | Alur yang butuh jawaban instan dan konsisten (pakai sync saja). |

**Arsitektur dasar yang menutup 80% kebutuhan:**

```text
Client (web/mobile)
   │
   ▼
CDN (static assets) ──► Object storage (file/gambar)
   │
   ▼
Load balancer / reverse proxy (TLS, rate limit)
   │
   ▼
App server (stateless, N instance)
   ├──► Cache (Redis)
   ├──► Database utama (Postgres + read replica)
   └──► Queue ──► Worker (email, render, integrasi)
```

**Prinsip:**
- **Stateless app server** — session di Redis/DB/JWT, bukan di memori instance. Ini yang membuat horizontal scaling mungkin.
- **Pecah service hanya kalau ada alasan nyata** — organisasi (tim terpisah), scaling (beban beda ekstrem), atau teknologi (butuh bahasa lain).
- **Database per service** kalau benar-benar microservices — jangan satu DB dipakai 5 service (distributed monolith).
- **Background job untuk semua yang lambat** — jangan blok request user untuk proses > 1–2 detik.

---

## 5. Database

**SQL vs NoSQL:**

| Kebutuhan | Pilihan |
| --- | --- |
| Data relasional, transaksi, konsistensi kuat | **SQL (PostgreSQL default)** |
| Dokumen fleksibel/schema sering berubah | Postgres JSONB (cukup untuk hampir semua kasus), MongoDB kalau benar-benar butuh |
| Key-value, cache, session, rate limit | Redis |
| Time-series (metrics, log) | TimescaleDB, ClickHouse, InfluxDB |
| Full-text search | Postgres FTS → Meilisearch/Typesense |
| Graph (relasi sosial, rekomendasi) | Postgres recursive CTE dulu, Neo4j kalau benar-benar perlu |
| Wide-column skala besar | Cassandra/ScyllaDB — jarang perlu, jangan mulai dari sini |

**Aturan PostgreSQL (default):**
- **Index kolom yang dipakai WHERE/JOIN/ORDER BY** — tapi jangan index semua (memperlambat write).
- **Hindari N+1 query** — pakai JOIN atau batch loading (DataLoader).
- **Connection pooling** (PgBouncer) kalau app server banyak dan stateless.
- **Normalisasi dulu, denormalisasi saat terukur** — bukan sebaliknya.
- **Transaksi untuk operasi multi-tabel** — jangan andalkan urutan write.
- **JSONB untuk data fleksibel** — tapi kolom yang sering difilter tetap kolom biasa.

**Replikasi vs sharding:**

| Teknik | Menyelesaikan | Biaya |
| --- | --- | --- |
| **Read replica** | Beban baca tinggi | Replikasi async → data bisa basi sedikit |
| **Sharding (partisi by key)** | Write/storage melebihi satu server | Kompleks: routing, rebalancing, cross-shard query |
| **Partitioning tabel** | Tabel raksasa (log, event) | Query harus menyertakan partition key |

**CAP praktis:** saat jaringan terputus, pilih **konsisten** (tolak write, aman untuk uang/stok) atau **available** (terima write, rekonsiliasi nanti — untuk like/view/chat). Tulis pilihan ini di desain.

---

## 6. Caching & Performance

**Urutan cache (dari paling murah):**

```text
Browser cache (Cache-Control) → CDN → App cache (Redis) → DB (materialized view / query cache)
```

| Strategi | Cara Kerja | Cocok Untuk |
| --- | --- | --- |
| **Cache-aside** | App baca cache; miss → query DB → simpan ke cache + TTL | Default untuk hampir semua kasus |
| **Write-through** | Write ke cache dan DB bersamaan | Data yang harus selalu segar saat dibaca |
| **Write-behind** | Write ke cache dulu, DB async | Throughput write tinggi, toleran kehilangan data sesaat |
| **TTL saja** | Data basi maksimal selama TTL | Feed, profil, konfigurasi — hampir selalu cukup |

**Aturan cache:**
- **Cache bukan source of truth** — data harus selalu bisa dibangun ulang dari DB.
- **TTL wajib** — cache tanpa TTL = memory leak + data hantu.
- **Invalidasi eksplisit** saat write, kalau TTL saja tidak cukup cepat.
- **Ukur hit rate** — cache di bawah 80% hit rate biasanya salah desain.

**Performa aplikasi (urutan cek):**
1. Query lambat → `EXPLAIN ANALYZE`, tambah index.
2. N+1 → batch/JOIN.
3. Payload besar → pagination (cursor-based untuk feed), compression, pilih kolom seperlunya.
4. Asset statis → CDN + cache header panjang + immutable filename.
5. CPU-bound → worker terpisah / bahasa lebih cepat.
6. Baru setelah itu: cache, replica, sharding.

---

## 7. Reliability & Scaling

| Kebutuhan | Solusi |
| --- | --- |
| App server bisa ditambah | Stateless + load balancer + health check |
| Deploy tanpa downtime | Rolling deploy, health check, graceful shutdown |
| Request gagal sementara | Retry + exponential backoff + jitter |
| Proses tidak boleh dobel | Idempotency key (mis. `Idempotency-Key` header, unique constraint) |
| Service downstream mati | Timeout + circuit breaker + fallback |
| Trafik jahat/abuse | Rate limiting per user/IP |
| Server mati | Redundancy (minimal 2 instance, multi-zone) |
| Data hilang | Backup otomatis + **uji restore berkala** (backup yang tidak pernah di-restore = tidak ada backup) |

**Tabel availability (SLA nines):**

| SLA | Downtime per tahun | Downtime per bulan |
| --- | --- | --- |
| 99% | 3,65 hari | 7,3 jam |
| 99,9% | 8,77 jam | 43,8 menit |
| 99,95% | 4,38 jam | 21,9 menit |
| 99,99% | 52,6 menit | 4,4 menit |
| 99,999% | 5,26 menit | 26 detik |

**Scaling:**
- **Vertical (besar-kan mesin)** — selalu coba ini dulu; murah dan sederhana sampai batas hardware.
- **Horizontal (tambah mesin)** — butuh stateless app; bottleneck pindah ke DB.
- **Tandai bottleneck berikutnya** — biasanya DB write, lalu queue, lalu biaya egress.

---

## 8. Komunikasi Antar Komponen

**Sync vs async:**

| Pola | Pakai Saat | Hindari Saat |
| --- | --- | --- |
| **REST/HTTP** | Default; client butuh jawaban langsung | Butuh streaming/duplex → WebSocket/SSE |
| **gRPC** | Internal antar-service, butuh performa & kontrak ketat | Client browser langsung |
| **GraphQL** | Banyak client dengan kebutuhan data berbeda | Satu client sederhana (REST cukup) |
| **Queue (async)** | Proses lambat, retry, burst traffic, decoupling | Butuh hasil instan untuk user |
| **Pub/sub** | 1 event → banyak consumer (notifikasi, audit, sinkronisasi) | Butuh urutan ketat & exactly-once |
| **Webhook** | Integrasi pihak ketiga (pembayaran, WA) | Antar-service internal (pakai queue) |

**Aturan async:**
- **At-least-once adalah default** — consumer wajib idempotent (dedupe by event ID).
- **Dead letter queue** — event gagal berulang jangan hilang diam-diam.
- **Retry dengan backoff** — jangan retry instan berkali-kali.
- **Outbox pattern** kalau harus konsisten antara DB write dan publish event (tulis event ke tabel yang sama dengan transaksi, worker yang publish).

---

## 9. Observability

| Pilar | Isi | Tool Umum |
| --- | --- | --- |
| **Logs** | Structured JSON (timestamp, level, request ID, user ID), jangan `console.log` bebas | Loki, CloudWatch, Better Stack |
| **Metrics** | RED (Rate, Errors, Duration) untuk request; USE (Utilization, Saturation, Errors) untuk resource | Prometheus + Grafana |
| **Traces** | Satu request → semua service yang dilewati | OpenTelemetry + Jaeger/Tempo |
| **Error tracking** | Stack trace + breadcrumb + release | Sentry |

**Aturan alerting:**
- Alert pada **gejala yang dirasakan user** (error rate, latency p99), bukan setiap penyebab (CPU naik belum tentu masalah).
- Setiap alert harus punya runbook: apa yang dicek, apa yang dilakukan.
- Alert yang tidak pernah direspons = noise. Hapus atau perbaiki.

---

## 10. Security Dasar

| Area | Praktik Wajib |
| --- | --- |
| **AuthN** | OAuth2/OIDC untuk login pihak ketiga; session cookie httpOnly untuk web; JWT hanya untuk antar-service (bukan disimpan di localStorage) |
| **AuthZ** | Cek otorisasi di server untuk setiap resource (jangan andalkan UI); least privilege untuk role DB/cloud |
| **Secrets** | Env var / secret manager, **tidak pernah di repo**; rotasi berkala |
| **Transport** | TLS di semua hop, HSTS |
| **Input** | Validasi di server (schema validation), parameterized query (SQL injection), escape output (XSS) |
| **Rate limit** | Login, register, endpoint mahal (email, OTP) |
| **Data pribadi** | Minimalkan PII, enkripsi at rest, hapus sesuai retensi, cek regulasi (UU PDP) |
| **Dependency** | Update rutin, audit (`npm audit`, Dependabot) |

---

## 11. Deployment & Operasional

| Topik | Praktik Minimal |
| --- | --- |
| **Environment** | dev, staging (data mirip prod), prod — konfigurasi via env var |
| **CI/CD** | Lint + test + build + deploy otomatis dari branch utama; deploy manual hanya darurat |
| **Container** | Docker untuk konsistensi; image kecil (multi-stage build) |
| **IaC** | Terraform kalau resource cloud > 10 dan ada lebih dari 1 environment |
| **Migrasi DB** | Versioned migration (Prisma/Drizzle/Flyway), backward-compatible (expand → migrate → contract) |
| **Feature flag** | Rilis kode tanpa langsung menyalakan fitur |
| **Rollback** | Harus bisa kembali ke versi sebelumnya < 5 menit |
| **Biaya** | Waspada egress, serverless per-invocation, DB managed besar; cek billing bulanan sebagai metric |

---

## 12. Kerangka Dokumen System Design (Template)

Dipakai saat menulis desain sistem nyata (RFC/ADR):

```markdown
# [Nama Sistem] — System Design

## 1. Konteks & Tujuan
Masalah apa yang diselesaikan, untuk siapa, kenapa sekarang.

## 2. Requirement
- Functional: ...
- Non-functional: QPS, latency p95/p99, availability, konsistensi, retensi data.

## 3. Constraint
Budget, deadline, tim, regulasi, sistem existing yang harus dipakai.

## 4. Estimasi Kapasitas
QPS rata-rata & peak, storage per tahun, bandwidth, ukuran cache.

## 5. Arsitektur High-Level
Diagram komponen + alur data utama (1 gambar/ASCII).

## 6. Data Model
Tabel/collection utama, relasi, index penting, strategi partisi.

## 7. API / Kontrak
Endpoint utama, format error, versioning, idempotency.

## 8. Scaling & Reliability
Bottleneck yang diantisipasi, rencana scale-out, backup, failure mode.

## 9. Security
AuthN/AuthZ, data pribadi, secrets, rate limit.

## 10. Observability
Metric & alert utama, log, trace.

## 11. Deployment
Environment, CI/CD, migrasi, rollback.

## 12. Tradeoff & Alternatif
Opsi yang ditolak dan alasannya. Apa yang dikorbankan oleh desain ini.

## 13. Open Questions
Hal yang belum diputuskan dan siapa yang memutuskan.
```

---

## 13. Anti-Pattern & Checklist Keputusan

**Anti-pattern yang paling mahal:**

| Anti-pattern | Kenapa Buruk |
| --- | --- |
| **Premature microservices** | Kompleksitas distribusi tanpa manfaat; distributed monolith |
| **Premature optimization** | Optimasi tanpa data = salah sasaran |
| **Shared database antar service** | Service tidak bisa independen; coupling tersembunyi |
| **Cache sebagai source of truth** | Data hilang saat cache mati |
| **Queue tanpa idempotency & DLQ** | Event dobel/hilang diam-diam |
| **Kubernetes untuk 1 app** | Biaya operasional > manfaat |
| **Resume-driven development** | Stack dipilih untuk CV, bukan produk |
| **Backup tanpa uji restore** | Backup = asumsi, bukan jaminan |
| **NoSQL untuk data transaksional** | Konsistensi jadi pekerjaan manual selamanya |
| **Monolith raksasa tanpa batas modul** | Semua orang takut deploy |

**Checklist sebelum finalisasi stack/arsitektur:**

- [ ] Requirement non-functional sudah ditulis angka (QPS, latency, availability)?
- [ ] Estimasi kapasitas 12 bulan ke depan sudah dihitung?
- [ ] Stack bisa dipelajari tim dalam < 2 minggu?
- [ ] Ada jalur scale-out tanpa rewrite (app stateless, DB bisa replica)?
- [ ] Backup + restore sudah diuji, bukan diasumsikan?
- [ ] Bottleneck pertama sudah diidentifikasi dan punya rencana?
- [ ] Tradeoff dan alternatif yang ditolak sudah ditulis?
- [ ] Biaya operasional bulanan sudah diestimasi?
- [ ] Semua data pribadi punya kebijakan retensi & akses?
- [ ] Bisa rollback deploy dalam < 5 menit?

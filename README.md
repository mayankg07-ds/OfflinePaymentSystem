# Offline Payment System — UPI via Bluetooth Mesh

A Spring Boot backend that demonstrates **offline UPI payments routed through a Bluetooth-style mesh network**. Imagine you're in a basement with zero connectivity. You send your friend ₹500. Your phone encrypts the payment, broadcasts it to nearby phones, and the packet hops device-to-device until *some* phone walks outside, gets 4G, and silently uploads it to this backend. The backend decrypts, deduplicates, and settles — exactly once.

This repo is the **server side** of that system, plus a software simulator of the mesh so you can run the entire flow on a single laptop without any real Bluetooth hardware.

**Built by Mayank** | Java 17 · Spring Boot 3.3 · H2 · Hybrid RSA+AES-GCM Encryption

---

## Table of Contents

1. [What this project proves](#what-this-project-proves)
2. [How to run it](#how-to-run-it)
3. [The demo flow (step by step)](#the-demo-flow-step-by-step)
4. [Architecture](#architecture)
5. [The three hard problems and how they're solved](#the-three-hard-problems-and-how-theyre-solved)
6. [File-by-file walkthrough](#file-by-file-walkthrough)
7. [API reference](#api-reference)
8. [Tests](#tests)
9. [What would change for production](#what-would-change-for-production)
10. [Honest limitations of the concept](#honest-limitations-of-the-concept)

---

## What this project proves

Three things working end to end:

1. **A payment can travel from sender to backend through untrusted intermediaries** without any of them being able to read or tamper with it — using Hybrid RSA-OAEP + AES-GCM encryption.
2. **Even if the same payment reaches the backend simultaneously through multiple bridge nodes, it settles exactly once** — via atomic compare-and-set on the ciphertext hash.
3. **A tampered or replayed packet is rejected** before it ever touches the ledger.

You can observe all three live from the dashboard.

---

## How to run it

### Prerequisites

- **JDK 17 or newer** on PATH (or `JAVA_HOME` set). Check with `java -version`.
- Nothing else — no database, no Redis, no Maven install. The wrapper handles it.

### Run on Windows

```cmd
mvnw.cmd spring-boot:run
```

The first run downloads Maven (~10 MB) and all dependencies (~80 MB) — allow a couple of minutes. Subsequent runs start in seconds.

### Run on Mac/Linux

```bash
./mvnw spring-boot:run
```

### Open the dashboard

Once you see `Started OfflinePaymentApplication in X.XXX seconds`, open:

**http://localhost:8080**

You'll get an interactive dashboard to drive the full payment flow.

### Stop the server

`Ctrl+C` in the terminal.

### Run the tests

```cmd
mvnw.cmd test
```

The key test is `IdempotencyConcurrencyTest` — it fires three threads delivering the same packet simultaneously and asserts exactly one settles.

---

## The demo flow (step by step)

The dashboard has four buttons that walk through the full pipeline:

### Step 1 — Compose a payment

Choose sender, receiver, amount, PIN. Click **"📤 Inject into Mesh"**.

**What happens on the backend:**
- Builds a `PaymentInstruction` with a unique nonce and current timestamp.
- Encrypts it with the server's RSA public key (hybrid encryption — details below).
- Wraps the ciphertext in a `MeshPacket` with TTL of 5.
- Hands the packet to `phone-alice`, an offline virtual device.

### Step 2 — Run gossip rounds

Click **"🔄 Run Gossip Round"** a couple of times.

Each round, every device that holds a packet broadcasts it to every device in Bluetooth range (simulated as everyone). TTL decrements per hop.

After 1 round: every device holds the packet. After 2 rounds: still every device — TTL is just lower. In the real system this happens as people walk past each other.

### Step 3 — Bridge node walks outside

Click **"📡 Bridges Upload to Backend"**.

`phone-bridge` is the only device with `hasInternet=true`. This simulates that phone stepping outside and getting 4G. It POSTs every packet it holds to `/api/bridge/ingest`.

The backend pipeline:
1. Hash the ciphertext (`SHA-256`).
2. Atomically claim the hash in the idempotency cache.
3. Decrypt with the server's RSA private key.
4. Verify freshness (`signedAt` within 24 hours).
5. Run debit/credit in a single DB transaction.

Watch the **Account Balances** table — money has moved. Watch the **Transaction Ledger** — a new row appears.

### Step 4 — Demonstrate idempotency

The idempotency guarantee is the hardest part of this design. To exercise the concurrent duplicate case, run:

```cmd
mvnw.cmd test -Dtest=IdempotencyConcurrencyTest#singlePacketDeliveredByThreeBridgesSettlesExactlyOnce
```

Three threads, one packet, simultaneous delivery. Exactly one `SETTLED`, two `DUPLICATE_DROPPED`, sender debited exactly once.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         SENDER PHONE (offline)                          │
│  PaymentInstruction { sender, receiver, amount, pinHash, nonce, time }  │
│              │                                                          │
│              ▼ encrypt with server's RSA public key                     │
│   MeshPacket { packetId, ttl, createdAt, ciphertext }                   │
└──────────────────────────────────────┬──────────────────────────────────┘
                                       │ Bluetooth gossip
                                       ▼
        ┌─────────┐  hop   ┌─────────┐  hop   ┌─────────┐
        │stranger1│ ─────▶ │stranger2│ ─────▶ │ bridge  │ ◀── walks outside
        └─────────┘        └─────────┘        └────┬────┘     gets 4G
                                                   │
                                                   ▼ HTTPS POST
┌─────────────────────────────────────────────────────────────────────────┐
│               SPRING BOOT BACKEND (this project)                        │
│                                                                         │
│  /api/bridge/ingest                                                     │
│       │                                                                 │
│       ▼                                                                 │
│  [1] hash ciphertext (SHA-256)                                          │
│       │                                                                 │
│       ▼                                                                 │
│  [2] IdempotencyService.claim(hash)  ◀── atomic putIfAbsent             │
│       │                                  Duplicates rejected here       │
│       ▼                                                                 │
│  [3] HybridCryptoService.decrypt(ciphertext)                            │
│       │       (RSA-OAEP unwraps AES key, AES-GCM decrypts payload       │
│       │        AND verifies auth tag — tampering = exception)           │
│       ▼                                                                 │
│  [4] Freshness check: signedAt within last 24h                          │
│       │                                                                 │
│       ▼                                                                 │
│  [5] SettlementService.settle()                                         │
│       @Transactional: debit sender, credit receiver, write ledger       │
│       @Version on Account = optimistic locking (defense in depth)       │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## The three hard problems and how they're solved

### Problem 1: Untrusted intermediates

A stranger's phone is carrying your transaction. How do you prevent them from reading the amount or changing it?

**Solution: Hybrid encryption (RSA-OAEP + AES-GCM).**

The sender encrypts the payload with the server's public key. Only the server holds the private key, so intermediates see opaque ciphertext.

RSA can only encrypt small data (~245 bytes for a 2048-bit key), so I use the standard hybrid pattern:

1. Generate a fresh AES-256 key per packet.
2. Encrypt the JSON payload with **AES-256-GCM** (fast + authenticated).
3. Encrypt just the AES key with **RSA-OAEP**.
4. Concatenate: `[256 bytes RSA-encrypted AES key][12 bytes IV][AES ciphertext + 16-byte GCM tag]`.

GCM is authenticated encryption — if an intermediate flips one bit anywhere in the ciphertext, decryption throws; the GCM tag won't verify. See [HybridCryptoService.java](src/main/java/com/mayankg07/offlinepaymentsystem/crypto/HybridCryptoService.java).

### Problem 2: The duplicate-storm

Three bridge nodes hold the same packet. They all walk outside simultaneously. If you naively process all three, the sender gets debited ₹1500 instead of ₹500.

**Solution: Atomic compare-and-set on the ciphertext hash.**

The first thing the server does on receiving a packet is compute `SHA-256(ciphertext)` and atomically claim that hash:

```java
// IdempotencyService.java
Instant prev = seen.putIfAbsent(packetHash, now);
return prev == null;  // true = first claimer, false = duplicate
```

`ConcurrentHashMap.putIfAbsent` is atomic. Even if 100 threads call it at the exact same nanosecond, exactly one gets `null` back. Only that one proceeds to decrypt and settle. The rest are short-circuited as `DUPLICATE_DROPPED`.

Why hash the ciphertext rather than the `packetId`?
- `packetId` can be rewritten by a malicious relay. Two copies of the same payment could have different IDs.
- Two legitimate deliveries of the same payment have byte-identical ciphertexts (same key + IV + plaintext = same output), so the hash is a reliable key.
- Hashing is cheap; decryption is not. We dedupe before spending CPU on RSA.

In production this `ConcurrentHashMap` becomes Redis: `SET key NX EX 86400`. Same semantics, distributed. There's also a DB-level unique index on `packet_hash` as defense-in-depth.

### Problem 3: Replay attacks

An attacker who captured a ciphertext could replay it later.

**Solution: Two layers.**

1. **`signedAt` timestamp inside the encrypted payload** — server rejects anything older than 24 hours. Attacker can't change `signedAt` without breaking the GCM tag.
2. **Nonce inside the encrypted payload** — even if Alice legitimately sends Bob ₹100 twice, the nonces differ → different ciphertexts → different hashes → both settle correctly. A replay of a specific signed packet is byte-identical, so the idempotency cache catches it.

See [BridgeIngestionService.java](src/main/java/com/mayankg07/offlinepaymentsystem/service/BridgeIngestionService.java).

---

## File-by-file walkthrough

```
offline-payment-system/
├── pom.xml                                       Maven build, Spring Boot 3.3, Java 17
├── mvnw, mvnw.cmd                                Maven wrapper (no install needed)
├── README.md                                     this file
└── src/main/
    ├── resources/
    │   ├── application.properties                H2 in-memory DB, port 8080, TTLs
    │   └── templates/dashboard.html              Interactive demo UI
    └── java/com/mayankg07/offlinepaymentsystem/
        ├── OfflinePaymentApplication.java        Spring Boot entry point
        │
        ├── model/                                ── Domain layer
        │   ├── Account.java                      JPA entity; @Version = optimistic lock
        │   ├── AccountRepository.java            Spring Data JPA
        │   ├── Transaction.java                  Settled-tx ledger; unique idx on packetHash
        │   ├── TransactionRepository.java        Spring Data JPA
        │   ├── MeshPacket.java                   Wire format — outer fields readable, ciphertext opaque
        │   └── PaymentInstruction.java           Decrypted payload (sender/receiver/amount/nonce/time)
        │
        ├── crypto/                               ── Cryptography layer
        │   ├── ServerKeyHolder.java              Generates RSA-2048 keypair on startup
        │   └── HybridCryptoService.java          RSA-OAEP + AES-256-GCM encrypt/decrypt + hash
        │
        ├── service/                              ── Business logic
        │   ├── DemoService.java                  Seeds accounts, simulates a sender phone
        │   ├── VirtualDevice.java                One simulated phone in the mesh
        │   ├── MeshSimulatorService.java         Gossip protocol across virtual devices
        │   ├── IdempotencyService.java           ConcurrentHashMap = JVM-local Redis SETNX
        │   ├── SettlementService.java            @Transactional debit + credit + ledger insert
        │   └── BridgeIngestionService.java       THE pipeline: hash → claim → decrypt → freshness → settle
        │
        ├── controller/                           ── HTTP layer
        │   ├── ApiController.java                All REST endpoints
        │   └── DashboardController.java          Serves the dashboard at /
        │
        └── config/
            └── AppConfig.java                    @EnableScheduling for cache eviction

src/test/java/com/mayankg07/offlinepaymentsystem/
└── IdempotencyConcurrencyTest.java               3-bridges-at-once test + tamper test
```

---

## API reference

| Method | Path | What it does |
|---|---|---|
| GET | `/` | Dashboard HTML |
| GET | `/api/server-key` | Server's RSA public key (base64) |
| GET | `/api/accounts` | All accounts and balances |
| GET | `/api/transactions` | Last 20 transactions |
| GET | `/api/mesh/state` | Current state of every virtual device |
| POST | `/api/demo/send` | Simulate sender phone — encrypt + inject packet |
| POST | `/api/mesh/gossip` | Run one round of gossip across the mesh |
| POST | `/api/mesh/flush` | Bridge nodes upload to backend (parallel) |
| POST | `/api/mesh/reset` | Clear mesh + idempotency cache |
| POST | `/api/bridge/ingest` | **Core endpoint.** Real bridges POST here |
| GET | `/h2-console` | Browse the in-memory database |

H2 console: JDBC URL `jdbc:h2:mem:offlinepayment`, username `sa`, no password.

### Request format for `/api/bridge/ingest`

```http
POST /api/bridge/ingest
Content-Type: application/json
X-Bridge-Node-Id: phone-bridge-42
X-Hop-Count: 3

{
  "packetId": "550e8400-e29b-41d4-a716-446655440000",
  "ttl": 2,
  "createdAt": 1730000000000,
  "ciphertext": "base64-encoded-RSA-and-AES-blob"
}
```

Response:
```json
{
  "outcome": "SETTLED",
  "packetHash": "a3f8c9...",
  "reason": null,
  "transactionId": 42
}
```

Possible outcomes: `SETTLED`, `DUPLICATE_DROPPED`, `INVALID`.

---

## Tests

```cmd
mvnw.cmd test
```

Three tests included:

- **`encryptDecryptRoundTrip`** — verifies hybrid encryption is symmetric.
- **`tamperedCiphertextIsRejected`** — flips a byte in the ciphertext, verifies `INVALID` is returned.
- **`singlePacketDeliveredByThreeBridgesSettlesExactlyOnce`** — the headline test. Three threads, one packet, simultaneous delivery. Asserts exactly one `SETTLED`, two `DUPLICATE_DROPPED`, and sender's balance changed by the amount exactly once.

---

## What would change for production

This project is shaped for demonstration and learning. Production swap-outs:

| In this project | Production equivalent |
|---|---|
| H2 in-memory DB | PostgreSQL / MySQL with replicas |
| `ConcurrentHashMap` idempotency | Redis `SET NX EX` |
| RSA keypair regenerated on startup | Private key in HSM (AWS KMS / HashiCorp Vault) |
| Server-side packet creation (`DemoService`) | Same logic on Android / Kotlin |
| Software mesh (`MeshSimulatorService`) | Real BLE GATT or Wi-Fi Direct |
| No auth on `/api/bridge/ingest` | Mutual TLS or signed bridge-node certificates |
| Seeded in-memory accounts | Real KYC'd users, VPAs, PIN verification |
| H2 console exposed | Disabled |
| No rate limiting | Per-bridge-node rate limit, per-sender velocity check |

The cryptography and idempotency logic is production-shaped. The infrastructure around it is what would change.

---

## Honest limitations of the concept

These are inherent to the "no internet anywhere in the chain" constraint — not bugs:

1. **The receiver cannot verify the sender has funds offline.** When the sender shows "₹500 sent," it's an IOU, not a settled payment. If the account is empty when the packet reaches the backend, settlement fails. This is why real offline UPI (UPI Lite) uses a pre-funded hardware-backed wallet.
2. **Double-spend is possible offline.** With ₹500 in the account, a sender could send the same amount to two different people in two different locations. Whichever packet hits the backend first wins; the other gets `REJECTED`.
3. **Bluetooth in practice is hard.** Background BLE on Android is heavily throttled since Android 8. iOS peripheral mode is locked down. Reliable device-to-device connections without active app foreground is a real engineering challenge this project skips entirely by simulating the mesh.
4. **Metadata privacy.** A stranger carries your encrypted transaction packet. They can't read it, but its existence is metadata. A real deployment would need regulatory disclosures.

The honest framing for this system is **"mesh-routed deferred settlement"** — not "real-time offline UPI." The cryptography and idempotency work is real engineering worth demonstrating; the connectivity assumptions are where the design simplifies.

---

## Troubleshooting

**`java: command not found`** — Install JDK 17+. On Windows: `winget install EclipseAdoptium.Temurin.17.JDK`.

**Port 8080 already in use** — Change `server.port` in `application.properties`.

**First run hangs** — It's downloading Maven + dependencies (~90 MB total). Give it 2–3 minutes. Subsequent starts take ~5 seconds.

**`mvnw.cmd` not recognized in PowerShell** — Prefix with `.\`: `.\mvnw.cmd spring-boot:run`.

**Tests flake intermittently** — The concurrency test is timing-sensitive. Run it 3× before filing a bug.

---

## License

MIT — use freely for learning, portfolios, and projects.

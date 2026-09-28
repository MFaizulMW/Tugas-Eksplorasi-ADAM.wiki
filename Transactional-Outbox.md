# 3. Transactional Outbox

Transactional Outbox menyelesaikan **masalah dual-write**: layanan harus menyimpan data ke database *dan* menerbitkan event ke broker, padahal keduanya tidak bisa dibungkus dalam satu transaksi.

## Masalahnya

Misalkan Order Service menyimpan order ke database, lalu mengirim `OrderPlaced` ke Kafka.

- Jika database berhasil tetapi pengiriman ke Kafka gagal, order tersimpan tapi layanan lain tidak pernah tahu.
- Jika event terkirim dulu tetapi database gagal, layanan lain memproses order yang sebenarnya tidak ada.

## Solusinya

Event tidak langsung dikirim ke broker. Event ditulis ke **tabel outbox** di database yang sama, dalam **transaksi yang sama** dengan data bisnis. Proses terpisah (relay) kemudian membaca tabel outbox dan menerbitkannya ke broker.

```mermaid
flowchart LR
    S[Order Service]
    subgraph DB[Database Order - 1 transaksi]
        O[(tabel orders)]
        X[(tabel outbox)]
    end
    S --> O
    S --> X
    X -->|dibaca| R[Relay<br/>polling / CDC]
    R -->|publish| B[Message Broker]
    B -->|kirim| C[Payment, Inventory]
```

Karena order dan event tersimpan atau gagal bersama, tidak ada lagi keadaan setengah jadi.

## Contoh Struktur Tabel Outbox

```sql
CREATE TABLE outbox (
  id             UUID PRIMARY KEY,
  aggregate_type VARCHAR(50),   -- mis. 'Order'
  aggregate_id   VARCHAR(50),   -- mis. 'ORD-1001'
  event_type     VARCHAR(100),  -- mis. 'OrderPlaced'
  payload        JSONB,
  created_at     TIMESTAMP,
  published_at   TIMESTAMP NULL
);
```

Contoh penulisan dalam satu transaksi:

```sql
BEGIN;
INSERT INTO orders (id, customer_id, total, status)
VALUES ('ORD-1001', 'C-55', 250000, 'PENDING');

INSERT INTO outbox (id, aggregate_type, aggregate_id, event_type, payload, created_at)
VALUES (gen_random_uuid(), 'Order', 'ORD-1001', 'OrderPlaced',
        '{"orderId":"ORD-1001","total":250000}', now());
COMMIT;
```

## Dua Cara Menjalankan Relay

| Cara | Cara kerja | Kelebihan | Kekurangan |
| --- | --- | --- | --- |
| Polling publisher | Berkala menjalankan query baris yang belum terkirim, kirim ke broker, lalu tandai terkirim | Sederhana, tanpa infrastruktur tambahan | Membebani database, ada jeda waktu |
| Log tailing (CDC) | Membaca transaction log database, misalnya dengan Debezium | Cepat dan tidak membebani query | Butuh infrastruktur CDC |

## Hal yang Perlu Diingat

- Relay bisa mengirim event yang sama lebih dari sekali, jadi consumer tetap harus idempotent.
- Tabel outbox perlu dibersihkan berkala agar tidak terus membesar.

## Bacaan Lanjutan

- [microservices.io: Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Debezium: Reliable Microservices Data Exchange With the Outbox Pattern](https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/)
- [AWS Prescriptive Guidance: Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

---

[[← Message Brokers|Message-Brokers]] | [[CDC →|Change-Data-Capture]]

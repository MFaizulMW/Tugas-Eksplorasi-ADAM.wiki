# 4. CDC (Change Data Capture)

CDC adalah teknik menangkap setiap perubahan data di database (INSERT, UPDATE, DELETE) lalu mengalirkannya sebagai event. Aplikasi tidak perlu diubah; perubahan diambil langsung dari database.

## Dua Pendekatan CDC

| Pendekatan | Cara kerja | Kelebihan | Kekurangan |
| --- | --- | --- | --- |
| Query-based | Query berkala berdasarkan kolom `updated_at` | Mudah dibuat | Tidak menangkap DELETE, ada jeda, membebani database |
| Log-based | Membaca transaction log database | Menangkap semua perubahan secara urut dan hampir real-time | Butuh akses khusus ke log dan tool tambahan |

Log-based CDC adalah pendekatan yang umum dipakai sekarang. Setiap database punya log sendiri: **binlog** di MySQL, **WAL** di PostgreSQL, **oplog** di MongoDB.

## Debezium

Debezium adalah tool CDC open-source yang paling populer. Biasanya berjalan sebagai connector di **Kafka Connect**: Debezium membaca log database, lalu menulis setiap perubahan ke topic Kafka.

```mermaid
flowchart LR
    DB[(PostgreSQL / MySQL)] -->|WAL / binlog| D[Debezium<br/>Kafka Connect]
    D --> K[Kafka topic]
    K --> E[Elasticsearch]
    K --> W[Data Warehouse]
    K --> S[Layanan lain]
```

Event perubahan dari Debezium berisi nilai `before` dan `after` dari baris yang berubah, plus jenis operasinya:

```json
{
  "op": "u",
  "before": { "id": "ORD-1001", "status": "PENDING" },
  "after":  { "id": "ORD-1001", "status": "PAID" },
  "source": { "table": "orders" }
}
```

Nilai `op`: `c` = create, `u` = update, `d` = delete, `r` = read (snapshot awal).

## Kegunaan CDC

- **Relay untuk Outbox**: Debezium membaca tabel outbox dan menerbitkan eventnya. Ini kombinasi yang paling direkomendasikan.
- **Sinkronisasi data**: menyalin data ke search engine (Elasticsearch), cache, atau data warehouse.
- **Membangun read model** untuk [[CQRS]].
- **Migrasi sistem lama**: mengalirkan data dari database legacy tanpa mengubah kodenya.

## CDC Mentah vs Outbox

CDC langsung dari tabel bisnis membocorkan struktur database internal ke layanan lain. Jika skema tabel berubah, consumer ikut rusak.

Karena itu, untuk komunikasi antar-layanan lebih baik memakai CDC pada [[tabel outbox|Transactional-Outbox]], sehingga event yang keluar punya format yang dirancang dengan sengaja.

## Bacaan Lanjutan

- [Confluent: What is Change Data Capture?](https://www.confluent.io/learn/change-data-capture/)
- [Debezium Documentation: Architecture](https://debezium.io/documentation/reference/stable/architecture.html)
- [Martin Kleppmann: Turning the database inside-out](https://martin.kleppmann.com/2015/03/04/turning-the-database-inside-out.html)

---

[[← Transactional Outbox|Transactional-Outbox]] | [[Saga →|Saga]]

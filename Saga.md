# 5. Saga

Saga adalah cara menjalankan satu proses bisnis yang melibatkan beberapa layanan, masing-masing dengan database sendiri, tanpa transaksi terdistribusi. Proses dipecah menjadi rangkaian **transaksi lokal**; jika satu langkah gagal, langkah yang sudah berhasil dibatalkan dengan **compensating transaction**.

## Mengapa Tidak Memakai Transaksi Terdistribusi?

Two-Phase Commit (2PC) mengunci data di semua layanan sampai semuanya siap. Cara ini lambat, membuat layanan saling bergantung, dan banyak broker atau database modern tidak mendukungnya. Saga menukar konsistensi instan dengan *eventual consistency*.

## Contoh: Proses Pemesanan

| Langkah | Layanan | Aksi | Kompensasi jika langkah berikutnya gagal |
| --- | --- | --- | --- |
| 1 | Order | Buat order berstatus PENDING | Ubah status order menjadi CANCELLED |
| 2 | Inventory | Reservasi stok | Lepaskan reservasi stok |
| 3 | Payment | Tagih pembayaran | Refund pembayaran |
| 4 | Order | Ubah status order menjadi CONFIRMED | Tidak perlu, ini langkah terakhir |

Jika pembayaran di langkah 3 gagal, saga menjalankan kompensasi mundur: lepaskan stok (langkah 2), lalu batalkan order (langkah 1).

## Dua Gaya Koordinasi

### Choreography

Tiap layanan mendengar event dan bereaksi sendiri, tanpa pengatur pusat.

```mermaid
sequenceDiagram
    participant O as Order
    participant I as Inventory
    participant P as Payment
    O->>I: OrderCreated
    I->>P: StockReserved
    P->>O: PaymentCompleted
    Note over O: Order CONFIRMED
```

### Orchestration

Satu orchestrator memberi perintah ke tiap layanan secara berurutan dan menangani kompensasi.

```mermaid
sequenceDiagram
    participant S as Saga Orchestrator
    participant I as Inventory
    participant P as Payment
    participant O as Order
    S->>I: ReserveStock
    I-->>S: StockReserved
    S->>P: ChargePayment
    P-->>S: PaymentFailed
    S->>I: ReleaseStock (kompensasi)
    S->>O: CancelOrder (kompensasi)
```

### Perbandingan

| Aspek | Choreography | Orchestration |
| --- | --- | --- |
| Cara kerja | Tiap layanan mendengar event dan bereaksi sendiri | Satu orchestrator memberi perintah ke tiap layanan |
| Contoh alur | `OrderCreated` memicu Inventory, `StockReserved` memicu Payment | Orchestrator mengirim `ReserveStock`, lalu `ChargePayment` |
| Kelebihan | Sederhana, tidak ada titik pusat | Alur mudah dibaca dan dipantau di satu tempat |
| Kekurangan | Alur tersebar, sulit dilacak saat langkah bertambah | Orchestrator bisa menjadi pusat logika yang terlalu gemuk |
| Cocok untuk | Saga pendek, 2 sampai 4 langkah | Saga panjang atau kompleks |

## Hal yang Perlu Diperhatikan

- **Tidak ada isolasi**: layanan lain bisa melihat data setengah jadi, misalnya order berstatus PENDING. Gunakan status perantara untuk menandainya.
- **Kompensasi harus dirancang**, tidak selalu berupa "undo" murni. Email yang sudah terkirim tidak bisa ditarik, jadi kompensasinya berupa email pembatalan.
- Setiap langkah dan kompensasi harus **idempotent** dan aman diulang.
- Pesan antar-langkah sebaiknya dikirim lewat [[Transactional Outbox|Transactional-Outbox]] agar tidak hilang.

## Bacaan Lanjutan

- [microservices.io: Saga](https://microservices.io/patterns/data/saga.html)
- [Microsoft Azure: Saga pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga)
- [Garcia-Molina & Salem (1987): Sagas](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)

---

[[← CDC|Change-Data-Capture]] | [[CQRS →|CQRS]]

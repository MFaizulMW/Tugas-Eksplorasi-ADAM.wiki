# 6. CQRS (Command Query Responsibility Segregation)

CQRS memisahkan model untuk **menulis** data (command) dari model untuk **membaca** data (query). Masing-masing bisa dirancang, disimpan, dan diskalakan secara terpisah.

## Ide Dasarnya

Dalam aplikasi biasa, satu model dan satu tabel dipakai untuk menulis sekaligus membaca. Masalahnya, kebutuhan keduanya berbeda:

- **Sisi tulis** butuh validasi aturan bisnis dan data yang ternormalisasi.
- **Sisi baca** butuh data siap tampil, sering gabungan dari banyak tabel atau layanan, dan cepat di-query.

| Aspek | Sisi Command (tulis) | Sisi Query (baca) |
| --- | --- | --- |
| Tugas | Mengubah state, menegakkan aturan bisnis | Mengembalikan data, tanpa mengubah apa pun |
| Contoh | `PlaceOrder`, `CancelOrder` | "Tampilkan riwayat order pelanggan C-55" |
| Penyimpanan | Database relasional ternormalisasi, atau event store | Tabel denormalisasi, Elasticsearch, Redis |
| Skala | Biasanya lebih jarang | Biasanya jauh lebih sering |

## Bagaimana Read Model Diperbarui

```mermaid
flowchart LR
    U[Client] -->|Command| W[Write Model]
    W --> WDB[(Write DB)]
    WDB -->|event via outbox / CDC| PR[Projector]
    PR --> RDB[(Read DB)]
    U -->|Query| R[Read Model]
    R --> RDB
```

Setiap perubahan di sisi tulis menghasilkan event, misalnya `OrderPlaced` atau `PaymentCompleted`. Sebuah **projector** mendengarkan event tersebut dan memperbarui read model. Event bisa berasal dari [[outbox|Transactional-Outbox]] atau [[CDC|Change-Data-Capture]].

Akibatnya, read model bersifat *eventually consistent*: ada jeda singkat sebelum data baru terlihat.

## CQRS dan Event Sourcing

Keduanya sering dipakai bersama, tetapi tidak wajib. Dengan event sourcing, sisi tulis menyimpan event; sisi baca membangun tampilan dari event tersebut. CQRS juga bisa dipakai tanpa event sourcing, misalnya database biasa di sisi tulis dan Elasticsearch di sisi baca.

## Kapan Memakai CQRS

- **Cocok**: beban baca jauh lebih besar dari beban tulis, tampilan membutuhkan data gabungan dari banyak layanan, atau domain bisnisnya kompleks.
- **Tidak cocok**: aplikasi CRUD sederhana. Martin Fowler mengingatkan bahwa CQRS menambah kompleksitas yang besar dan hanya layak dipakai di bagian sistem yang benar-benar membutuhkannya.

## Bacaan Lanjutan

- [Martin Fowler: CQRS](https://martinfowler.com/bliki/CQRS.html)
- [Microsoft Azure: CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs)
- [microservices.io: CQRS](https://microservices.io/patterns/data/cqrs.html)

---

[[← Saga|Saga]] | [[Referensi →|Referensi]]

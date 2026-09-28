# Event-Driven Data Architecture

Wiki ini membahas enam topik inti dalam arsitektur data berbasis event. Setiap topik menjawab masalah yang muncul dari topik sebelumnya, jadi sebaiknya dibaca berurutan.

## Daftar Materi

| # | Topik | Masalah yang dijawab |
| --- | --- | --- |
| 1 | [[Events]] | Bagaimana layanan memberi tahu layanan lain bahwa sesuatu telah terjadi |
| 2 | [[Message Brokers\|Message-Brokers]] | Bagaimana event dikirim dan diterima secara andal tanpa layanan saling menunggu |
| 3 | [[Transactional Outbox\|Transactional-Outbox]] | Bagaimana menyimpan data dan menerbitkan event tanpa salah satunya hilang |
| 4 | [[CDC (Change Data Capture)\|Change-Data-Capture]] | Bagaimana perubahan di database otomatis diubah menjadi aliran event |
| 5 | [[Saga]] | Bagaimana menjalankan satu proses bisnis yang melintasi banyak layanan dan database |
| 6 | [[CQRS]] | Bagaimana memisahkan model tulis dan model baca agar masing-masing optimal |

## Contoh Kasus

Contoh yang dipakai di seluruh wiki: sebuah toko online dengan layanan **Order**, **Payment**, **Inventory**, dan **Shipping**, masing-masing punya database sendiri.

## Gambaran Besar

```mermaid
flowchart LR
    A[Events] --> B[Message Broker]
    B --> C[Transactional Outbox]
    C --> D[CDC]
    D --> E[Saga]
    D --> F[CQRS]
```

Keenam topik membentuk satu rantai. **Event** adalah bahasa komunikasinya, **message broker** adalah jalurnya, **outbox** dan **CDC** menjamin event tidak hilang saat data disimpan, **Saga** memakai event untuk menjalankan proses lintas layanan, dan **CQRS** memakai event untuk membangun tampilan baca yang cepat.

Harga dari semua ini adalah *eventual consistency* dan kompleksitas operasional, jadi terapkan hanya pada bagian sistem yang memang membutuhkannya.

Lihat juga: [[Referensi]]

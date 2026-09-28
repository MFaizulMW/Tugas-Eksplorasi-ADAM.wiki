# 2. Message Brokers

Message broker adalah perantara yang menerima event dari **producer** lalu mengantarkannya ke **consumer**. Dengan broker, producer tidak perlu tahu siapa penerimanya dan tidak perlu menunggu penerima siap.

```mermaid
flowchart LR
    P[Producer<br/>Order Service] -->|OrderPlaced| B[(Message Broker)]
    B --> C1[Consumer<br/>Payment]
    B --> C2[Consumer<br/>Inventory]
    B --> C3[Consumer<br/>Shipping]
```

## Dua Model Utama

| Aspek | Model Queue (mis. RabbitMQ) | Model Log (mis. Apache Kafka) |
| --- | --- | --- |
| Cara simpan | Pesan dihapus setelah diproses | Pesan disimpan dalam log sesuai masa retensi |
| Konsumen | Pesan dibagi ke pekerja; satu pesan diproses satu pekerja | Banyak consumer group membaca log yang sama, masing-masing dengan posisinya (offset) |
| Replay | Tidak bisa membaca ulang pesan lama | Bisa membaca ulang dari offset mana pun |
| Urutan | Umumnya per queue | Terjamin per partition |
| Cocok untuk | Antrian tugas, routing yang fleksibel | Aliran event bervolume tinggi, event sourcing, integrasi data |

## Istilah Penting

- **Topic / Queue**: tempat event dikelompokkan, misalnya topic `orders`.
- **Partition**: potongan topic di Kafka agar bisa diproses paralel. Event dengan key yang sama (misalnya `orderId`) masuk partition yang sama sehingga urutannya terjaga.
- **Consumer group**: sekumpulan consumer yang berbagi beban membaca satu topic.
- **Acknowledgement / Commit offset**: tanda bahwa consumer sudah selesai memproses pesan.
- **Dead Letter Queue (DLQ)**: tempat menampung pesan yang terus gagal diproses.

## Delivery Semantics

1. **At-most-once**: pesan bisa hilang, tapi tidak pernah dobel.
2. **At-least-once**: pesan tidak hilang, tapi bisa datang dobel. Ini pilihan paling umum.
3. **Exactly-once**: pesan diproses tepat satu kali. Hanya bisa dicapai dalam batas tertentu, misalnya transaksi di dalam Kafka.

> **Penting:** karena at-least-once paling sering dipakai, consumer harus **idempotent**. Memproses event yang sama dua kali tidak boleh menghasilkan efek ganda. Caranya, simpan `eventId` yang sudah diproses dan lewati jika muncul lagi.

## Bacaan Lanjutan

- [Jay Kreps: The Log](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying)
- [Apache Kafka: Introduction](https://kafka.apache.org/intro)
- [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials)
- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/)

---

[[← Events|Events]] | [[Transactional Outbox →|Transactional-Outbox]]
